<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { PinInput } from '#lib/components/ui/pin-input/index.js';
	import { Spinner } from '#lib/components/ui/spinner/index.js';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import { _ } from '#lib/i18n/index';
	import { onDestroy, onMount, tick } from 'svelte';
	import {
		applySharedPaste,
		cancelPasteShareSession,
		fetchPasteShareData,
		normalizePasteShareCode,
		openPasteShareData,
		pasteShareCodeLength,
		registerPasteShareReceiver
	} from '#lib/client/pasteShare';
	import CheckCircle2Icon from '@lucide/svelte/icons/check-circle-2';

	let phase = $state<'entering' | 'connecting' | 'waiting' | 'success'>('entering');
	let errorKey = $state<string | null>(null);
	let code = $state('');
	let codeInput = $state<HTMLInputElement | null>(null);

	let keypair: { publicKey: Uint8Array; privateKey: Uint8Array } | null = null;
	let pollTimer: ReturnType<typeof setInterval> | undefined;
	let pollInFlight = false;
	// Bumped whenever an attempt ends, so its in-flight requests are ignored.
	let attempt = 0;

	const errorKeys = {
		'not-found': 'quickShare.invalidCode',
		conflict: 'quickShare.alreadyUsed',
		captcha: 'quickShare.captchaFailed',
		error: 'quickShare.connectFailed'
	};

	function setCode(value: string) {
		const normalized = normalizePasteShareCode(value);
		if (normalized !== code) errorKey = null;
		code = normalized;
	}

	async function submit() {
		if (phase !== 'entering' || code.length !== pasteShareCodeLength) return;

		const currentAttempt = ++attempt;
		const submittedCode = code;
		errorKey = null;
		phase = 'connecting';

		const result = await registerPasteShareReceiver(submittedCode);
		if (currentAttempt !== attempt) {
			// Cancelled while connecting, so let the sender know nobody is waiting.
			if (result.status === 'ok') void cancelPasteShareSession(submittedCode);
			return;
		}

		if (result.status !== 'ok') {
			await stop(errorKeys[result.status]);
			return;
		}

		keypair = result.keypair;
		phase = 'waiting';
		void poll();
		pollTimer = setInterval(() => void poll(), 2500);
	}

	async function poll() {
		if (!keypair || pollInFlight) return;

		const currentAttempt = attempt;
		const { publicKey, privateKey } = keypair;
		pollInFlight = true;
		try {
			const result = await fetchPasteShareData(code);
			if (currentAttempt !== attempt) return;

			if (result.status === 'not-found') {
				code = '';
				await stop('quickShare.senderEnded');
				return;
			}
			if (result.status !== 'ok') return;

			const payload = await openPasteShareData(result.cipher, publicKey, privateKey);
			if (currentAttempt !== attempt) return;

			if (!payload) {
				void cancelPasteShareSession(code);
				code = '';
				await stop('quickShare.receiveFailed');
				return;
			}

			clearInterval(pollTimer);
			phase = 'success';
			await applySharedPaste(payload.pasteId, payload.masterKey);
			// Removing the session is what tells the sender the paste arrived.
			void cancelPasteShareSession(code);
			await goto(resolve(`/[pasteId]#${payload.masterKey}`, { pasteId: payload.pasteId }));
		} finally {
			pollInFlight = false;
		}
	}

	async function stop(messageKey: string | null = null) {
		attempt++;
		clearInterval(pollTimer);
		keypair = null;
		errorKey = messageKey;
		phase = 'entering';
		// The input is disabled until the DOM updates.
		await tick();
		codeInput?.focus();
	}

	function cancel() {
		if (phase === 'waiting') void cancelPasteShareSession(code);
		code = '';
		void stop();
	}

	onMount(() => codeInput?.focus());

	onDestroy(() => {
		attempt++;
		clearInterval(pollTimer);
		if (phase === 'waiting') void cancelPasteShareSession(code);
	});
</script>

<div class="flex flex-col items-center gap-4">
	<PinInput
		bind:value={() => code, setCode}
		bind:inputRef={codeInput}
		maxlength={pasteShareCodeLength}
		groupSize={4}
		pattern="^[0-9A-Za-z]*$"
		pasteTransformer={normalizePasteShareCode}
		onComplete={() => void submit()}
		disabled={phase !== 'entering'}
		inputmode="text"
		autocomplete="off"
		autocapitalize="characters"
		spellcheck="false"
		aria-label={$_('quickShare.codeLabel')}
		aria-invalid={errorKey ? 'true' : undefined}
	/>

	<div role="status" class="text-center text-sm">
		{#if phase === 'connecting' || phase === 'waiting'}
			<span class="flex items-center justify-center gap-2">
				<Spinner class="size-4" />
				{phase === 'connecting' ? $_('quickShare.connecting') : $_('quickShare.waiting')}
			</span>
		{:else if phase === 'success'}
			<span class="text-primary flex items-center justify-center gap-2">
				<CheckCircle2Icon size={16} />
				{$_('quickShare.success')}
			</span>
		{:else if errorKey}
			<span class="text-destructive">{$_(errorKey)}</span>
		{:else}
			<span class="text-muted-foreground">{$_('quickShare.codeLocation')}</span>
		{/if}
	</div>

	{#if phase === 'connecting' || phase === 'waiting'}
		<Button variant="ghost" onclick={cancel}>{$_('quickShare.cancel')}</Button>
	{:else if errorKey && code.length === pasteShareCodeLength}
		<Button variant="secondary" onclick={() => void submit()}>{$_('quickShare.tryAgain')}</Button>
	{/if}
</div>
