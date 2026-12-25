<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { _ } from '#lib/i18n/index';
	import { onDestroy, onMount } from 'svelte';
	import { get } from 'svelte/store';
	import {
		cancelPasteShareSession,
		createPasteShareSession,
		getPasteShareStatus,
		sendPasteShareData,
		type PasteSharePayload
	} from '#lib/client/pasteShare';
	import { getToast } from '#lib/client/toasts';
	import SendIcon from '@lucide/svelte/icons/send';
	import SmartphoneIcon from '@lucide/svelte/icons/smartphone';
	import CheckCircle2Icon from '@lucide/svelte/icons/check-circle-2';

	let {
		pasteId,
		masterKey,
		initialSession = null,
		oncancel
	}: {
		pasteId: string;
		masterKey: string;
		initialSession?: { code: string; expires: string } | null;
		oncancel?: () => void;
	} = $props();

	let phase = $state<'idle' | 'showing' | 'awaiting-send' | 'sent'>('idle');

	let code = $state('');
	let expiresAt = $state(0);
	let receiverPublicKey = $state<string | null>(null);
	let now = $state(Date.now());

	let pollTimer: ReturnType<typeof setInterval> | undefined;
	let clockTimer: ReturnType<typeof setInterval> | undefined;
	let pollGeneration = 0;
	let pollInFlight = false;

	const remainingSeconds = $derived(Math.max(0, Math.ceil((expiresAt - now) / 1000)));

	function startSession(codeValue: string, expiryValue: Date) {
		code = codeValue;
		expiresAt = expiryValue.getTime();
		receiverPublicKey = null;
		phase = 'showing';
		startPolling();
		startClock();
	}

	onMount(() => {
		if (initialSession) startSession(initialSession.code, new Date(initialSession.expires));
	});

	async function generate() {
		const session = await createPasteShareSession();
		if (!session) {
			getToast().error(get(_)('quickShare.generateFailed'));
			oncancel?.();
			return;
		}

		startSession(session.code, new Date(session.expires));
	}

	async function poll() {
		if (!code || pollInFlight) return;

		const generation = pollGeneration;
		pollInFlight = true;
		try {
			if (Date.now() > expiresAt) {
				await cancel();
				getToast().error(get(_)('quickShare.expired'));
				return;
			}

			const status = await getPasteShareStatus(code);
			if (generation !== pollGeneration) return;

			if (!status) {
				await cancel();
				getToast().error(get(_)('quickShare.expired'));
				return;
			}

			if (status.status === 'completed') {
				stopPolling();
				phase = 'sent';
				return;
			}

			if (status.receiverPublicKey) {
				receiverPublicKey = status.receiverPublicKey;
				phase = 'awaiting-send';
			}
		} finally {
			pollInFlight = false;
		}
	}

	async function send() {
		if (!code || !receiverPublicKey) return;

		const payload: PasteSharePayload = {
			pasteId,
			masterKey
		};

		const success = await sendPasteShareData(code, receiverPublicKey, payload);
		if (!success) {
			await cancel();
			getToast().error(get(_)('quickShare.sendFailed'));
			return;
		}

		await poll();
		if (phase === 'awaiting-send') phase = 'sent';

		getToast().success(get(_)('quickShare.sent'));
	}

	async function cancel() {
		stopPolling();
		stopClock();
		if (code) await cancelPasteShareSession(code);
		code = '';
		receiverPublicKey = null;
		phase = 'idle';
		oncancel?.();
	}

	function startPolling() {
		stopPolling();
		void poll();
		pollTimer = setInterval(() => void poll(), 2500);
	}

	function stopPolling() {
		pollGeneration++;
		if (pollTimer) {
			clearInterval(pollTimer);
			pollTimer = undefined;
		}
	}

	function startClock() {
		stopClock();
		now = Date.now();
		clockTimer = setInterval(() => {
			now = Date.now();
		}, 1000);
	}

	function stopClock() {
		if (clockTimer) {
			clearInterval(clockTimer);
			clockTimer = undefined;
		}
	}

	onDestroy(() => {
		stopPolling();
		stopClock();
		// Closing the dialog unmounts this component, so the code must stop working here.
		if (code) void cancelPasteShareSession(code);
	});
</script>

{#if phase === 'idle'}
	<div class="flex flex-col gap-4">
		<Button class="w-full" onclick={generate}>
			<SmartphoneIcon size={16} />
			{$_('quickShare.generate')}
		</Button>
	</div>
{:else}
	<div class="flex flex-col gap-4">
		{#if phase === 'showing' || phase === 'awaiting-send'}
			<div class="flex justify-center gap-2">
				{#each code.split('') as char, index (index)}
					<span
						class="bg-foreground/5 border-border text-foreground flex aspect-square max-w-12 min-w-0 flex-1 items-center justify-center rounded-lg border font-mono text-2xl"
						>{char}</span
					>
				{/each}
			</div>

			<p class="text-muted-foreground text-sm">
				{phase === 'awaiting-send'
					? $_('quickShare.deviceConnected')
					: $_('quickShare.waitingForDevice')}
			</p>

			<p class="text-muted-foreground text-sm">
				{$_('quickShare.expiresIn', { seconds: remainingSeconds })}
			</p>

			<div class="flex gap-2">
				{#if phase === 'awaiting-send'}
					<Button class="flex-1" onclick={send}>
						<SendIcon size={16} />
						{$_('quickShare.send')}
					</Button>
				{/if}
				<Button variant="ghost" class="flex-1" onclick={cancel}>
					{$_('quickShare.cancel')}
				</Button>
			</div>
		{:else if phase === 'sent'}
			<div class="text-primary flex items-center justify-center gap-2">
				<CheckCircle2Icon size={20} />
				<span>{$_('quickShare.sent')}</span>
			</div>
			<Button variant="secondary" class="w-full" onclick={() => void cancel()}>
				{$_('quickShare.done')}
			</Button>
		{/if}
	</div>
{/if}
