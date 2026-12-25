<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { Spinner } from '#lib/components/ui/spinner/index.js';
	import { _ } from '#lib/i18n/index';
	import { onDestroy, onMount, tick } from 'svelte';
	import {
		cancelPasteShareSession,
		createPasteShareSession,
		getPasteShareStatus,
		sendPasteShareData
	} from '#lib/client/pasteShare';
	import SendIcon from '@lucide/svelte/icons/send';
	import SmartphoneIcon from '@lucide/svelte/icons/smartphone';
	import CheckCircle2Icon from '@lucide/svelte/icons/check-circle-2';

	let {
		pasteId,
		masterKey,
		onclose
	}: {
		pasteId: string;
		masterKey: string;
		onclose: () => void;
	} = $props();

	type Phase = 'creating' | 'showing' | 'approving' | 'sending' | 'sent' | 'delivered' | 'ended';

	let phase = $state<Phase>('creating');
	let endedKey = $state('');
	let sendFailed = $state(false);
	let code = $state('');
	let expiresAt = $state(0);
	let now = $state(Date.now());
	let sendButton = $state<HTMLElement | null>(null);

	let receiverPublicKey: string | null = null;
	let pollTimer: ReturnType<typeof setInterval> | undefined;
	let clockTimer: ReturnType<typeof setInterval> | undefined;
	let pollInFlight = false;
	let destroyed = false;

	const remainingTime = $derived.by(() => {
		const seconds = Math.max(0, Math.ceil((expiresAt - now) / 1000));
		return `${Math.floor(seconds / 60)}:${String(seconds % 60).padStart(2, '0')}`;
	});

	async function start() {
		phase = 'creating';
		sendFailed = false;
		receiverPublicKey = null;

		const session = await createPasteShareSession();
		if (destroyed) {
			if (session) void cancelPasteShareSession(session.code);
			return;
		}
		if (!session) {
			end('quickShare.generateFailed');
			return;
		}

		code = session.code;
		expiresAt = new Date(session.expires).getTime();
		now = Date.now();
		phase = 'showing';
		pollTimer = setInterval(() => void poll(), 2500);
		clockTimer = setInterval(() => (now = Date.now()), 1000);
	}

	function stopTimers() {
		clearInterval(pollTimer);
		clearInterval(clockTimer);
	}

	function end(messageKey: string) {
		stopTimers();
		endedKey = messageKey;
		phase = 'ended';
	}

	async function poll() {
		if (pollInFlight) return;

		pollInFlight = true;
		try {
			const result = await getPasteShareStatus(code);
			if (destroyed) return;

			if (result.status === 'not-found') {
				// The receiver removes the session once it has opened the paste.
				if (phase === 'sent' && Date.now() < expiresAt) {
					stopTimers();
					phase = 'delivered';
				} else {
					end('quickShare.receiverEnded');
				}
			} else if (result.status === 'completed') {
				phase = 'sent';
			} else if (result.status === 'awaiting' && phase === 'showing') {
				receiverPublicKey = result.receiverPublicKey;
				phase = 'approving';
				await tick();
				sendButton?.focus();
			}
		} finally {
			pollInFlight = false;
		}
	}

	async function send() {
		if (phase !== 'approving' || !receiverPublicKey) return;

		sendFailed = false;
		phase = 'sending';

		const success = await sendPasteShareData(code, receiverPublicKey, { pasteId, masterKey });
		// A poll may have already moved things on.
		if (destroyed || phase !== 'sending') return;

		if (success) {
			phase = 'sent';
			return;
		}

		// The upload may have landed even though its response was lost.
		const result = await getPasteShareStatus(code);
		if (destroyed || phase !== 'sending') return;

		if (result.status === 'completed') {
			phase = 'sent';
		} else if (result.status === 'not-found') {
			end('quickShare.receiverEnded');
		} else {
			sendFailed = true;
			phase = 'approving';
			await tick();
			sendButton?.focus();
		}
	}

	onMount(() => void start());

	onDestroy(() => {
		destroyed = true;
		stopTimers();
		// Closing the dialog revokes the code, unless the paste is already on its way to the receiver.
		if (phase === 'showing' || phase === 'approving') void cancelPasteShareSession(code);
	});
</script>

{#snippet expiry()}
	<p class="text-muted-foreground text-center text-xs tabular-nums">
		{$_('quickShare.expiresIn', { time: remainingTime })}
	</p>
{/snippet}

<div class="flex flex-col gap-4">
	{#if phase === 'creating'}
		<div class="flex justify-center py-6"><Spinner class="size-6" /></div>
	{:else if phase === 'showing'}
		<p class="text-muted-foreground text-sm">{$_('quickShare.enterOnDevice')}</p>

		<div
			role="img"
			aria-label={code.split('').join(' ')}
			class="flex items-center justify-center gap-1.5 sm:gap-2"
		>
			{#each code.split('') as char, index (index)}
				{#if index === 4}
					<span class="bg-border h-0.5 w-2 shrink-0 rounded-full"></span>
				{/if}
				<span
					class="bg-foreground/5 border-border text-foreground flex aspect-square max-w-12 min-w-0 flex-1 items-center justify-center rounded-lg border font-mono text-xl sm:text-2xl"
				>
					{char}
				</span>
			{/each}
		</div>

		<p role="status" class="flex items-center justify-center gap-2 text-sm">
			<Spinner class="size-4" />
			{$_('quickShare.waitingForDevice')}
		</p>
		{@render expiry()}
	{:else if phase === 'approving' || phase === 'sending'}
		<div role="status" class="flex flex-col items-center gap-2 py-2 text-center">
			<SmartphoneIcon class="text-primary size-8" />
			<p class="font-medium">{$_('quickShare.deviceConnected')}</p>
			<p class="text-muted-foreground text-sm">{$_('quickShare.approveHint')}</p>
			{#if sendFailed}
				<p class="text-destructive text-sm">{$_('quickShare.sendFailed')}</p>
			{/if}
		</div>

		<div class="flex gap-2">
			<Button
				variant="secondary"
				size="lg"
				class="flex-1"
				disabled={phase === 'sending'}
				onclick={onclose}
			>
				{$_('quickShare.dontSend')}
			</Button>
			<Button
				bind:ref={sendButton}
				size="lg"
				class="flex-1"
				disabled={phase === 'sending'}
				onclick={send}
			>
				{#if phase === 'sending'}
					<Spinner class="size-4" />
					{$_('quickShare.sending')}
				{:else}
					<SendIcon size={16} />
					{$_('quickShare.send')}
				{/if}
			</Button>
		</div>
		{@render expiry()}
	{:else if phase === 'sent' || phase === 'delivered'}
		<div role="status" class="flex flex-col items-center gap-2 py-2 text-center">
			{#if phase === 'sent'}
				<Spinner class="size-8" />
				<p class="font-medium">{$_('quickShare.sent')}</p>
			{:else}
				<CheckCircle2Icon class="text-primary size-8" />
				<p class="font-medium">{$_('quickShare.delivered')}</p>
			{/if}
		</div>
		<Button variant="secondary" size="lg" class="w-full" onclick={onclose}>
			{$_('quickShare.done')}
		</Button>
	{:else}
		<p role="status" class="py-2 text-center text-sm">{$_(endedKey)}</p>
		<Button size="lg" class="w-full" onclick={() => void start()}>
			{$_('quickShare.generate')}
		</Button>
	{/if}
</div>
