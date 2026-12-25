<script lang="ts">
	import * as Card from '#lib/components/ui/card/index.js';
	import { Checkbox } from '#lib/components/ui/checkbox/index.js';
	import * as Dialog from '#lib/components/ui/dialog/index.js';
	import * as Kbd from '#lib/components/ui/kbd/index.js';
	import ConfirmPopover from '#lib/components/ConfirmPopover.svelte';
	import ExpirySelect from '#lib/components/ExpirySelect.svelte';
	import LanguageCombobox from '#lib/components/LanguageCombobox.svelte';
	import { Button } from '#lib/components/ui/button/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { Label } from '#lib/components/ui/label/index.js';
	import { goto } from '$app/navigation';
	import { page } from '$app/state';
	import { localDb, type Paste } from '#lib/client/dexie';
	import {
		deriveExistingKeyFromMaster,
		secretBoxDecryptFromMaster,
		secretBoxEncryptFromMaster
	} from '#lib/client/sodiumWrapped';
	import { authStore, themeStore, rawModeStore } from '#lib/client/stores';
	import { getToast } from '#lib/client/toasts';
	import Loading from '#lib/components/Loading.svelte';
	import sodium from 'libsodium-wrappers-sumo';
	import CommandIcon from '@lucide/svelte/icons/command';
	import QrCodeIcon from '@lucide/svelte/icons/qr-code';
	import ShareIcon from '@lucide/svelte/icons/share-2';
	import TrashIcon from '@lucide/svelte/icons/trash';
	import Mousetrap from 'mousetrap';
	import { onMount, tick } from 'svelte';
	import Highlight, { HighlightAuto, LineNumbers } from 'svelte-highlight';
	import type { LanguageType } from 'svelte-highlight/languages';
	import atonOneDark from 'svelte-highlight/styles/atom-one-dark';
	import atonOneLight from 'svelte-highlight/styles/atom-one-light';
	import { _ } from '#lib/i18n/index';
	import QrCode from '#lib/components/QrCode.svelte';
	import { get } from 'svelte/store';
	import { pasteDeletionTimes } from '#lib/client/paste';
	import { generatePassphrase } from '#lib/client/passphrase';
	import KeyIcon from '@lucide/svelte/icons/key';
	import CodeIcon from '@lucide/svelte/icons/code';
	import DownloadIcon from '@lucide/svelte/icons/download';
	import EyeIcon from '@lucide/svelte/icons/eye';
	import MinimizeIcon from '@lucide/svelte/icons/minimize-2';
	import TextIcon from '@lucide/svelte/icons/text';
	import CopyIcon from '@lucide/svelte/icons/copy';
	import SendIcon from '@lucide/svelte/icons/send';
	import { resolve } from '$app/paths';
	import PasteShareSender from '#lib/components/PasteShareSender.svelte';
	import { createPasteShareSession } from '#lib/client/pasteShare';

	let { data } = $props();

	let rawMasterKey: Uint8Array;
	let rawPaste: string = $state('');

	let preWrap = $state(data.wrapWords);
	let hasPassphrase = $state(data.hasPassphrase);

	let localStored: Paste | undefined = $state();

	let pasteDownloading = $state(true);

	let supportedLangs: {
		[key: string]: LanguageType<string>;
	} = $state({});
	let langImport: LanguageType<string> | null = $state(null);

	let qrCodeOpen = $state(false);
	let shortcutsOpen = $state(false);
	let passphraseOpen = $state(false);

	let generatedPassphrase = $state('');
	let passphraseCopied = $state(false);
	let settingsOpen = $state(false);
	let deleting = $state(false);
	let pendingAction = $state('');
	let deleteConfirmOpen = $state(false);
	let removePassphraseConfirmOpen = $state(false);

	let isMarkdown = $state(false);
	let showRenderedMarkdown = $state(false);

	let highlightStyle: string = $state(atonOneLight);

	$effect(() => {
		$themeStore;
		if (typeof document !== 'undefined') {
			const bg = getComputedStyle(document.documentElement).getPropertyValue('--background').trim();
			const match = bg.match(/oklch\((\d+(?:\.\d+)?)%/);
			if (match) {
				highlightStyle = parseFloat(match[1]) > 50 ? atonOneLight : atonOneDark;
			}
		}
	});

	async function loadSupportedLangs() {
		const rawSupportedLangs: { [key: string]: any } = await import('svelte-highlight/languages');

		supportedLangs = Object.keys(rawSupportedLangs).reduce(
			(result: { [key: string]: any }, key) => {
				if (key !== 'default') {
					result[key] = rawSupportedLangs[key];
				}
				return result;
			},
			{}
		);
	}

	function handleError(error: string) {
		getToast().error(error);
		goto(resolve('/'));
	}

	let senderMasterKey = $derived((localStored?.masterKey ?? '') as string);

	let senderSession = $state<{ code: string; expires: string } | null>(null);
	let sendPasteOpen = $state(false);

	async function openSendPaste() {
		const session = await createPasteShareSession();
		if (!session) {
			getToast().error(get(_)('quickShare.generateFailed'));
			return;
		}

		senderSession = session;
		sendPasteOpen = true;
	}

	async function deletePaste() {
		if (!localStored || !localStored.accessKey) return;
		deleting = true;
		try {
			const deletePasteResponse = await fetch(`/api/paste/${page.params.pasteId}`, {
				method: 'DELETE',
				headers: {
					Authorization: `Bearer ${localStored.accessKey}`
				}
			});

			if (deletePasteResponse.ok) {
				await localDb.pastes.delete(page.params.pasteId);
				getToast().success(get(_)('paste_actions.delete.success'));
				goto(resolve('/'));
			} else {
				getToast().error('Could not delete paste. Please try again.');
			}
		} catch {
			getToast().error('Could not delete paste. Please try again.');
		} finally {
			deleting = false;
			deleteConfirmOpen = false;
		}
	}

	let pasteName: string | undefined = $state();
	async function updatePaste(payload: FormData, action: string, errorMessage: string) {
		if (!localStored?.accessKey || pendingAction) return false;
		pendingAction = action;
		try {
			const response = await fetch(`/api/paste/${page.params.pasteId}`, {
				method: 'POST',
				body: payload,
				headers: { Authorization: `Bearer ${localStored.accessKey}` }
			});
			if (response.ok) return true;
		} catch {
			// Report network and server errors in the same place.
		} finally {
			pendingAction = '';
		}
		getToast().error(errorMessage);
		return false;
	}

	async function setName(event: SubmitEvent) {
		event.preventDefault();

		if (!pasteName || !localStored || !localStored.accessKey) return;

		const nameEncrypted = secretBoxEncryptFromMaster(
			new TextEncoder().encode(pasteName),
			rawMasterKey
		);

		const updatePayload = new FormData();
		updatePayload.append('codeName', sodium.to_base64(nameEncrypted.data.value));
		updatePayload.append('codeNameNonce', sodium.to_base64(nameEncrypted.data.nonce));
		updatePayload.append('codeNameKeySalt', sodium.to_base64(nameEncrypted.key.salt));

		if (await updatePaste(updatePayload, 'rename', 'Could not rename paste. Please try again.')) {
			getToast().success(get(_)('paste_actions.rename.success'));
			if (!$authStore) {
				await localDb.pastes.update(page.params.pasteId, { name: pasteName });
			}
		}
	}

	let expireAfter: number | undefined = $state();
	const expireLabel = $derived(
		pasteDeletionTimes().find((time) => time.value === expireAfter)?.label
	);
	async function setExpire(value: number) {
		expireAfter = value;
		if (!localStored || !localStored.accessKey) return;

		const updatePayload = new FormData();
		updatePayload.append('expireAfter', value.toString());

		if (await updatePaste(updatePayload, 'expiry', 'Could not update expiry. Please try again.')) {
			getToast().success(
				get(_)('paste_actions.expire.success').replace('{period}', expireLabel ?? '')
			);
		}
	}

	let selectedLang: string | undefined = $state();
	async function setLang(language: string) {
		selectedLang = language;
		if (!localStored || !localStored.accessKey) return;

		const langEncrypted = secretBoxEncryptFromMaster(
			new TextEncoder().encode(language),
			rawMasterKey
		);

		const updatePayload = new FormData();
		updatePayload.append('langName', sodium.to_base64(langEncrypted.data.value));
		updatePayload.append('langNonce', sodium.to_base64(langEncrypted.data.nonce));
		updatePayload.append('langKeySalt', sodium.to_base64(langEncrypted.key.salt));

		if (
			await updatePaste(updatePayload, 'language', 'Could not update language. Please try again.')
		) {
			getToast().success(get(_)('paste_actions.lang_updated'));
			langImport = supportedLangs[language];
			isMarkdown = language === 'markdown';
		}
	}

	async function setPreWrap(requestedWrap: boolean) {
		if (!localStored || !localStored.accessKey) return;
		preWrap = requestedWrap;

		const updatePayload = new FormData();
		updatePayload.append('wrapWords', requestedWrap.toString());

		if (
			!(await updatePaste(
				updatePayload,
				'wrap',
				'Could not update line wrapping. Please try again.'
			))
		) {
			preWrap = !requestedWrap;
		}
	}

	async function setPassphrase() {
		if (!localStored || !localStored.accessKey) return;

		const passphrase = await generatePassphrase();
		generatedPassphrase = passphrase;
		passphraseCopied = false;

		const updatePayload = new FormData();
		updatePayload.append('passphrase', passphrase);

		if (
			await updatePaste(updatePayload, 'passphrase', 'Could not set passphrase. Please try again.')
		) {
			hasPassphrase = true;
			getToast().success(get(_)('paste_actions.passphrase.success'));
			passphraseOpen = true;
		}
	}

	async function removePassphrase() {
		if (!localStored || !localStored.accessKey) return;

		const updatePayload = new FormData();
		updatePayload.append('passphrase', '');

		if (
			await updatePaste(
				updatePayload,
				'passphrase',
				'Could not remove passphrase. Please try again.'
			)
		) {
			hasPassphrase = false;
			getToast().success('Passphrase removed');
			removePassphraseConfirmOpen = false;
		}
	}

	async function sharePaste() {
		await navigator.clipboard.writeText(page.url.href);
		getToast().success(get(_)('paste_actions.share.success'));
	}

	async function copyPassphrase() {
		await navigator.clipboard.writeText(generatedPassphrase);
		passphraseCopied = true;
		getToast().success(get(_)('paste_actions.passphrase.copied'));
	}

	async function copyCode() {
		await navigator.clipboard.writeText(rawPaste);
		getToast().success(get(_)('paste_actions.clipboard.success'));
	}

	async function downloadPaste() {
		const anchor = document.createElement('a');
		const url = window.URL.createObjectURL(new Blob([rawPaste], { type: 'text/plain' }));
		anchor.download = pasteName ?? 'Unknown';
		anchor.href = url;
		anchor.click();
		window.URL.revokeObjectURL(url);
	}

	onMount(async () => {
		if (data.passphraseRequired) {
			goto(
				resolve('/[pasteId]/passphrase', { pasteId: page.params.pasteId as string }) +
					window.location.hash
			);
			return;
		}

		await sodium.ready;

		try {
			rawMasterKey = sodium.from_base64(window.location.hash.replace('#', ''));
		} catch {}
		if (!rawMasterKey) {
			handleError(get(_)('view.invalid_format'));
			return;
		}

		if (data.account) {
			authStore.subscribe((auth) => {
				if (!auth || !data.account) return;

				const rawEncryptionKey = sodium.from_base64(auth.encryptionKey);

				const rawPasteKey = sodium.crypto_secretbox_open_easy(
					sodium.from_base64(data.account.paste.key),
					sodium.from_base64(data.account.paste.nonce),
					rawEncryptionKey
				);

				const rawAccessKey = sodium.crypto_secretbox_open_easy(
					sodium.from_base64(data.account.accessKey.key),
					sodium.from_base64(data.account.accessKey.nonce),
					rawEncryptionKey
				);

				localStored = {
					id: page.params.pasteId as string,
					accessKey: sodium.to_base64(rawAccessKey),
					masterKey: sodium.to_base64(rawPasteKey),
					created: data.account.created,
					name: undefined
				};
			});
		} else {
			const result = await localDb.pastes.get(page.params.pasteId);
			if (result) {
				localStored = result;
			} else {
				await localDb.pastes.add({
					id: page.params.pasteId as string,
					masterKey: sodium.to_base64(rawMasterKey),
					accessKey: undefined,
					created: data.created,
					name: pasteName
				});
			}
		}

		const totalChunks = data.totalChunks;
		if (!totalChunks) {
			handleError(get(_)('view.invalid_format'));
			return;
		}

		const fileKey = deriveExistingKeyFromMaster(
			sodium.crypto_secretstream_xchacha20poly1305_KEYBYTES,
			rawMasterKey,
			sodium.from_base64(data.keySalt)
		);

		const state = sodium.crypto_secretstream_xchacha20poly1305_init_pull(
			sodium.from_base64(data.header),
			fileKey.rawKey
		);

		const decryptedChunks: string[] = [];
		for (let i = 0; i < totalChunks; i++) {
			const resp = await fetch(`${data.chunksUrlBase}/${i}`);
			if (!resp.ok) {
				handleError(get(_)('view.cdn_down'));
				return;
			}

			const encrypted = new Uint8Array(await resp.arrayBuffer());
			const decryptedChunk = sodium.crypto_secretstream_xchacha20poly1305_pull(
				state,
				encrypted,
				null
			);

			if (decryptedChunk) {
				decryptedChunks.push(new TextDecoder().decode(decryptedChunk.message));
			} else {
				handleError(get(_)('view.invalid_format'));
				return;
			}
		}
		rawPaste = decryptedChunks.join('');

		await loadSupportedLangs();

		if (data.language) {
			const rawLang = new TextDecoder().decode(
				secretBoxDecryptFromMaster(
					{
						value: sodium.from_base64(data.language.value),
						nonce: sodium.from_base64(data.language.nonce)
					},
					{ value: rawMasterKey, salt: sodium.from_base64(data.language.keySalt) }
				).rawData
			);

			if (rawLang in supportedLangs) {
				selectedLang = rawLang;
				langImport = supportedLangs[rawLang];
			}

			if (rawLang === 'markdown') {
				isMarkdown = true;
			}
		}

		if (data.name.value) {
			pasteName = new TextDecoder().decode(
				secretBoxDecryptFromMaster(
					{
						value: sodium.from_base64(data.name.value),
						nonce: sodium.from_base64(data.name.nonce)
					},
					{ value: rawMasterKey, salt: sodium.from_base64(data.name.keySalt) }
				).rawData
			);
		}

		if (data.expireAfter !== null) {
			expireAfter = data.expireAfter;
		}

		pasteDownloading = false;
		await tick();

		Mousetrap.bind(['command+a', 'ctrl+a'], () => {
			copyCode();
			return false;
		});

		Mousetrap.bind(['command+x', 'ctrl+x'], () => {
			sharePaste();
			return false;
		});

		Mousetrap.bind(['command+s', 'ctrl+s'], () => {
			downloadPaste();
			return false;
		});
	});
</script>

<svelte:head>
	{@html highlightStyle}

	{#if preWrap}
		<style>
			pre > code {
				white-space: pre-wrap !important;
			}
		</style>
	{/if}
</svelte:head>

{#snippet pasteAction(Icon: typeof CopyIcon, label: string, onclick: () => void)}
	<!-- Icon above the label on mobile so long translations have room to wrap. -->
	<Button
		variant="secondary"
		class="h-auto min-w-0 flex-col py-2.5 whitespace-normal sm:min-h-8 sm:flex-row sm:py-1"
		{onclick}
	>
		<Icon />
		<span class="max-w-full min-w-0 wrap-break-word">{label}</span>
	</Button>
{/snippet}

<Dialog.Root bind:open={qrCodeOpen}>
	<Dialog.Content class="sm:max-w-md">
		<Dialog.Header>
			<Dialog.Title>{$_('paste_actions.qr_code.model.header')}</Dialog.Title>
		</Dialog.Header>
		<div class="flex justify-center p-2">
			<QrCode data={page.url.href} />
		</div>
	</Dialog.Content>
</Dialog.Root>

<Dialog.Root bind:open={shortcutsOpen}>
	<Dialog.Content class="sm:max-w-sm">
		<Dialog.Header>
			<Dialog.Title>{$_('shortcuts')}</Dialog.Title>
		</Dialog.Header>
		<div class="divide-border divide-y">
			<div class="flex items-center justify-between py-2.5">
				<span>{$_('paste_actions.share.button')}</span>
				<Kbd.Group>
					<Kbd.Root>Ctrl</Kbd.Root>
					<span class="text-muted-foreground text-xs">+</span>
					<Kbd.Root>X</Kbd.Root>
				</Kbd.Group>
			</div>
			<div class="flex items-center justify-between py-2.5">
				<span>{$_('paste_actions.clipboard.button')}</span>
				<Kbd.Group>
					<Kbd.Root>Ctrl</Kbd.Root>
					<span class="text-muted-foreground text-xs">+</span>
					<Kbd.Root>A</Kbd.Root>
				</Kbd.Group>
			</div>
			<div class="flex items-center justify-between py-2.5">
				<span>{$_('paste_actions.download.button')}</span>
				<Kbd.Group>
					<Kbd.Root>Ctrl</Kbd.Root>
					<span class="text-muted-foreground text-xs">+</span>
					<Kbd.Root>S</Kbd.Root>
				</Kbd.Group>
			</div>
		</div>
	</Dialog.Content>
</Dialog.Root>

<Dialog.Root bind:open={passphraseOpen}>
	<Dialog.Content class="sm:max-w-md">
		<Dialog.Header>
			<Dialog.Title>{$_('paste_actions.passphrase.model.header')}</Dialog.Title>
		</Dialog.Header>
		<Dialog.Description>{$_('paste_actions.passphrase.description')}</Dialog.Description>
		<div class="bg-foreground/5 rounded-lg p-3 font-mono text-sm break-all">
			{generatedPassphrase}
		</div>
		<Button class="w-full" onclick={copyPassphrase}>
			<CopyIcon />
			{passphraseCopied
				? $_('paste_actions.passphrase.copied')
				: $_('paste_actions.passphrase.copy')}
		</Button>
	</Dialog.Content>
</Dialog.Root>

<Dialog.Root bind:open={sendPasteOpen}>
	<Dialog.Content class="sm:max-w-md">
		<Dialog.Header>
			<Dialog.Title>{$_('paste_actions.send_to_device.model.header')}</Dialog.Title>
		</Dialog.Header>
		{#if senderMasterKey}
			<PasteShareSender
				pasteId={page.params.pasteId as string}
				masterKey={senderMasterKey}
				initialSession={senderSession}
				oncancel={() => (sendPasteOpen = false)}
			/>
		{/if}
	</Dialog.Content>
</Dialog.Root>

{#if pasteDownloading}
	<Loading />
{:else}
	<div
		class={`flex flex-col gap-4 p-4 pb-24 sm:p-6 md:pb-6 ${localStored?.accessKey && !$rawModeStore ? 'md:grid md:grid-cols-[minmax(0,1fr)_16rem] md:grid-rows-[auto_1fr]' : ''}`}
	>
		{#if localStored && localStored.accessKey && !$rawModeStore}
			<Card.Root
				class="w-full [--card-spacing:--spacing(5)] md:col-start-2 md:row-start-2 md:self-start"
				><Card.Content class="flex flex-col gap-4">
					<div class="border-border border-b pb-3">
						<button
							type="button"
							class="flex w-full items-center justify-between text-left md:pointer-events-none"
							aria-expanded={settingsOpen}
							onclick={() => (settingsOpen = !settingsOpen)}
						>
							<span class="text-foreground text-lg font-semibold">{$_('paste_owner')}</span>
							<span class="md:hidden" aria-hidden="true">{settingsOpen ? '−' : '+'}</span>
						</button>
					</div>
					<div class={settingsOpen ? 'flex flex-col gap-4 md:contents' : 'hidden md:contents'}>
						<form onsubmit={setName}>
							<Label class="mb-2" for="name-paste">{$_('paste_actions.rename.button')}</Label>
							<div class="flex items-center gap-1">
								<Input
									bind:value={pasteName}
									type="text"
									class="flex-1"
									id="name-paste"
									disabled={!!pendingAction}
								/>
								<Button type="submit" disabled={!!pendingAction || !pasteName}
									>{pendingAction === 'rename' ? 'Saving…' : 'Save'}</Button
								>
							</div>
						</form>

						<div>
							<Label class="mb-2" for="delete-after">{$_('paste_actions.expire.button')}</Label>
							<ExpirySelect
								id="delete-after"
								value={expireAfter}
								onchange={setExpire}
								disabled={!!pendingAction}
							/>
						</div>

						<div>
							<Label class="mb-2" for="lang">{$_('paste_actions.language')}</Label>
							<LanguageCombobox
								id="lang"
								languages={Object.keys(supportedLangs)}
								value={selectedLang}
								onchange={setLang}
								disabled={!!pendingAction}
							/>
						</div>

						<div class="flex items-center justify-between">
							<Label for="wrap-words">{$_('paste_actions.wrap_words')}</Label>
							<Checkbox
								id="wrap-words"
								checked={preWrap}
								onCheckedChange={setPreWrap}
								disabled={!!pendingAction}
							/>
						</div>

						<div class="border-border flex flex-col gap-2 border-t pt-3">
							{#if hasPassphrase}
								<ConfirmPopover
									bind:open={removePassphraseConfirmOpen}
									title="Remove the passphrase?"
									description="Anyone with the paste link will be able to open it."
									confirmLabel={pendingAction === 'passphrase' ? 'Removing…' : 'Remove'}
									disabled={!!pendingAction}
									busy={!!pendingAction}
									onconfirm={removePassphrase}
								>
									<TrashIcon /> Remove passphrase
								</ConfirmPopover>
							{:else}
								<Button class="w-full" onclick={setPassphrase} disabled={!!pendingAction}>
									<KeyIcon size={16} />
									{$_('paste_actions.passphrase.button')}</Button
								>
							{/if}

							<Button variant="ghost" class="w-full" onclick={() => (shortcutsOpen = true)}>
								<CommandIcon size={16} /> {$_('shortcuts')}</Button
							>

							<ConfirmPopover
								bind:open={deleteConfirmOpen}
								variant="destructive"
								title="Delete this paste?"
								description="This cannot be undone."
								confirmLabel={deleting ? 'Deleting…' : 'Delete'}
								busy={deleting}
								onconfirm={deletePaste}
							>
								<TrashIcon />
								{$_('paste_actions.delete.button')}
							</ConfirmPopover>
						</div>
					</div>
				</Card.Content></Card.Root
			>
		{/if}

		<div class="contents">
			<div class="min-w-0 md:col-start-1 md:row-start-1">
				{#if !$rawModeStore}
					<div class="mb-4">
						<h1
							class="text-foreground truncate text-xl font-semibold"
							title={pasteName ?? 'Untitled paste'}
						>
							{pasteName ?? 'Untitled paste'}
						</h1>
						<div class="text-muted-foreground mt-1 flex flex-wrap gap-x-3 gap-y-1 text-xs">
							{#if selectedLang}<span>{selectedLang}</span>{/if}
							{#if data.created}<span>Created {new Date(data.created).toLocaleDateString()}</span
								>{/if}
							{#if expireLabel}<span>Expires: {expireLabel}</span>{/if}
						</div>
					</div>
				{/if}
				<div class="mb-3 max-w-full">
					<div class="grid auto-rows-fr grid-cols-2 gap-2 sm:flex sm:flex-wrap sm:items-center">
						{@render pasteAction(CopyIcon, $_('paste_actions.clipboard.button'), copyCode)}
						{@render pasteAction(DownloadIcon, $_('paste_actions.download.button'), downloadPaste)}
						{@render pasteAction(ShareIcon, $_('paste_actions.share.button'), sharePaste)}
						{@render pasteAction(
							QrCodeIcon,
							$_('paste_actions.qr_code.button'),
							() => (qrCodeOpen = true)
						)}
						{@render pasteAction(
							SendIcon,
							$_('paste_actions.send_to_device.button'),
							openSendPaste
						)}
						{#if isMarkdown && !$rawModeStore}
							{@render pasteAction(
								showRenderedMarkdown ? CodeIcon : EyeIcon,
								showRenderedMarkdown
									? $_('paste_actions.show_code')
									: $_('paste_actions.render_markdown'),
								() => (showRenderedMarkdown = !showRenderedMarkdown)
							)}
						{/if}
						{@render pasteAction(
							$rawModeStore ? MinimizeIcon : TextIcon,
							$rawModeStore ? $_('paste_actions.exit_raw_mode') : $_('paste_actions.raw_mode'),
							() => rawModeStore.set(!$rawModeStore)
						)}
					</div>
				</div>
			</div>
			<div
				class={$rawModeStore
					? 'min-w-0 overflow-x-auto md:col-start-1 md:row-start-2'
					: 'border-border min-w-0 overflow-x-auto rounded-lg border md:col-start-1 md:row-start-2'}
			>
				{#if showRenderedMarkdown && !$rawModeStore}
					<div class="markdown-render p-4 sm:p-6">
						{#await import('@humanspeak/svelte-markdown') then mod}
							{@const SvelteMarkdown = mod.default}
							<SvelteMarkdown source={rawPaste} />
						{/await}
					</div>
				{:else if langImport}
					<Highlight language={langImport} code={rawPaste} let:highlighted>
						{#if !$rawModeStore}
							<LineNumbers {highlighted} hideBorder />
						{:else}
							{@html highlighted}
						{/if}
					</Highlight>
				{:else}
					<HighlightAuto code={rawPaste} let:highlighted>
						{#if !$rawModeStore}
							<LineNumbers {highlighted} hideBorder />
						{:else}
							{@html highlighted}
						{/if}
					</HighlightAuto>
				{/if}
			</div>
		</div>
	</div>
{/if}
