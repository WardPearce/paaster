<script lang="ts">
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
	import CommandIcon from 'lucide-svelte/icons/command';
	import QrCodeIcon from 'lucide-svelte/icons/qr-code';
	import ShareIcon from 'lucide-svelte/icons/share-2';
	import TrashIcon from 'lucide-svelte/icons/trash';
	import Mousetrap from 'mousetrap';
	import { onMount, tick } from 'svelte';
	import Highlight, { HighlightAuto, LineNumbers } from 'svelte-highlight';
	import type { LanguageType } from 'svelte-highlight/languages';
	import atonOneDark from 'svelte-highlight/styles/atom-one-dark';
	import atonOneLight from 'svelte-highlight/styles/atom-one-light';
	import { _ } from '#lib/i18n/index';
	import Select from 'svelte-select';
	import QrCode from '#lib/components/QrCode.svelte';
	import { get } from 'svelte/store';
	import { pasteDeletionTimes } from '#lib/client/paste';
	import { generatePassphrase } from '#lib/client/passphrase';
	import KeyIcon from 'lucide-svelte/icons/key';
	import CopyIcon from 'lucide-svelte/icons/copy';
	import SendIcon from 'lucide-svelte/icons/send';
	import { HSOverlay } from 'flyonui/flyonui.js';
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

	let qrCodeOverlay: HSOverlay;
	let shortcutsOverlay: HSOverlay;
	let passphraseOverlay: HSOverlay;
	let sendPasteOverlay: HSOverlay;

	let generatedPassphrase = $state('');
	let passphraseCopied = $state(false);
	let settingsOpen = $state(false);
	let deleting = $state(false);
	let pendingAction = $state('');
	let deleteConfirmOpen = $state(false);
	let removePassphraseConfirmOpen = $state(false);
	let deletePopoverElement = $state<HTMLElement>();
	let removePassphrasePopoverElement = $state<HTMLElement>();

	function closeConfirmationsOnOutsideClick(event: MouseEvent) {
		if (deleteConfirmOpen && !deletePopoverElement?.contains(event.target as Node)) {
			deleteConfirmOpen = false;
		}
		if (
			removePassphraseConfirmOpen &&
			!removePassphrasePopoverElement?.contains(event.target as Node)
		) {
			removePassphraseConfirmOpen = false;
		}
	}

	function closeConfirmationsOnEscape(event: KeyboardEvent) {
		if (event.key === 'Escape') {
			deleteConfirmOpen = false;
			removePassphraseConfirmOpen = false;
		}
	}

	let isMarkdown = $state(false);
	let showRenderedMarkdown = $state(false);

	let highlightStyle: string = $state(atonOneLight);

	$effect(() => {
		$themeStore;
		if (typeof document !== 'undefined') {
			const bg = getComputedStyle(document.documentElement)
				.getPropertyValue('--color-base-100')
				.trim();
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

	function closeSendPaste() {
		sendPasteOverlay.close();
		sendPasteOpen = false;
	}

	async function openSendPaste() {
		const session = await createPasteShareSession();
		if (!session) {
			getToast().error(get(_)('quickShare.generateFailed'));
			return;
		}

		senderSession = session;
		sendPasteOpen = true;
		sendPasteOverlay.open();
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

	let expireTime:
		| {
				value: number | null;
				label: string;
		  }
		| undefined = $state();
	async function setExpire() {
		if (!expireTime || !expireTime.value || !localStored || !localStored.accessKey) return;

		const updatePayload = new FormData();
		updatePayload.append('expireAfter', expireTime.value.toString());

		if (await updatePaste(updatePayload, 'expiry', 'Could not update expiry. Please try again.')) {
			getToast().success(
				get(_)('paste_actions.expire.success').replace('{period}', expireTime.label)
			);
		}
	}

	let selectedLang: { label: string; value: string } | undefined = $state();
	async function setLang() {
		if (!selectedLang || !localStored || !localStored.accessKey) return;

		const langEncrypted = secretBoxEncryptFromMaster(
			new TextEncoder().encode(selectedLang.value),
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
			langImport = supportedLangs[selectedLang.value];
			isMarkdown = selectedLang.value === 'markdown';
		}
	}

	async function setPreWrap(event: Event) {
		if (!localStored || !localStored.accessKey) return;
		const requestedWrap = (event.currentTarget as HTMLInputElement).checked;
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
			passphraseOverlay.open();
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
				selectedLang = { value: rawLang, label: rawLang };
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
			// Allows us to change the period label in the future.
			pasteDeletionTimes().forEach((time) => {
				if (time.value === data.expireAfter) {
					expireTime = time;
					return true;
				}
			});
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

		qrCodeOverlay = new HSOverlay(document.querySelector('#qr-code') as HTMLElement);
		shortcutsOverlay = new HSOverlay(document.querySelector('#shortcuts') as HTMLElement);
		passphraseOverlay = new HSOverlay(document.querySelector('#passphrase') as HTMLElement);
		sendPasteOverlay = new HSOverlay(document.querySelector('#send-paste') as HTMLElement);
		sendPasteOverlay.el.addEventListener('close.overlay', () => {
			sendPasteOpen = false;
		});
	});
</script>

<svelte:document
	onclick={closeConfirmationsOnOutsideClick}
	onkeydown={closeConfirmationsOnEscape}
/>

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

<div
	id="qr-code"
	class="overlay modal overlay-open:opacity-100 modal-middle overlay-open:duration-300 hidden"
	role="dialog"
	tabindex="-1"
>
	<div class="modal-dialog overlay-open:opacity-100 overlay-open:duration-300 sm:max-w-md">
		<div class="modal-content border-base-content/20 border">
			<div class="modal-header">
				<h1 class="modal-title">{$_('paste_actions.qr_code.model.header')}</h1>
				<button type="button" class="btn btn-text btn-sm" onclick={() => qrCodeOverlay.close()}>
					✕
				</button>
			</div>
			<div class="modal-body flex justify-center p-6">
				<QrCode data={page.url.href} />
			</div>
		</div>
	</div>
</div>

<div
	id="shortcuts"
	class="overlay modal overlay-open:opacity-100 modal-middle hidden"
	role="dialog"
	tabindex="-1"
>
	<div class="modal-dialog overlay-open:opacity-100 sm:max-w-sm">
		<div class="modal-content border-base-content/20 border">
			<div class="modal-header">
				<h1 class="modal-title">{$_('shortcuts')}</h1>
				<button type="button" class="btn btn-text btn-sm" onclick={() => shortcutsOverlay.close()}>
					✕
				</button>
			</div>
			<div class="modal-body divide-base-content/10 divide-y">
				<div class="flex items-center justify-between py-2.5">
					<span class="text-base-content text-sm">{$_('paste_actions.share.button')}</span>
					<div class="flex items-center gap-1">
						<kbd class="kbd kbd-sm">Ctrl</kbd>
						<span class="text-base-content/40 text-xs">+</span>
						<kbd class="kbd kbd-sm">X</kbd>
					</div>
				</div>
				<div class="flex items-center justify-between py-2.5">
					<span class="text-base-content text-sm">{$_('paste_actions.clipboard.button')}</span>
					<div class="flex items-center gap-1">
						<kbd class="kbd kbd-sm">Ctrl</kbd>
						<span class="text-base-content/40 text-xs">+</span>
						<kbd class="kbd kbd-sm">A</kbd>
					</div>
				</div>
				<div class="flex items-center justify-between py-2.5">
					<span class="text-base-content text-sm">{$_('paste_actions.download.button')}</span>
					<div class="flex items-center gap-1">
						<kbd class="kbd kbd-sm">Ctrl</kbd>
						<span class="text-base-content/40 text-xs">+</span>
						<kbd class="kbd kbd-sm">S</kbd>
					</div>
				</div>
			</div>
		</div>
	</div>
</div>

<div
	id="passphrase"
	class="overlay modal overlay-open:opacity-100 modal-middle hidden"
	role="dialog"
	tabindex="-1"
>
	<div class="modal-dialog overlay-open:opacity-100 sm:max-w-md">
		<div class="modal-content border-base-content/20 border">
			<div class="modal-header">
				<h1 class="modal-title">{$_('paste_actions.passphrase.model.header')}</h1>
				<button type="button" class="btn btn-text btn-sm" onclick={() => passphraseOverlay.close()}>
					✕
				</button>
			</div>
			<div class="modal-body flex flex-col gap-4 p-6">
				<p class="text-base-content/70 text-sm">{$_('paste_actions.passphrase.description')}</p>
				<div
					class="bg-base-content/5 flex items-center justify-between gap-2 rounded-lg p-3 font-mono text-sm break-all"
				>
					<span>{generatedPassphrase}</span>
				</div>
				<button class="btn btn-primary btn-sm w-full" onclick={copyPassphrase}>
					<CopyIcon size={16} />
					{passphraseCopied
						? $_('paste_actions.passphrase.copied')
						: $_('paste_actions.passphrase.copy')}
				</button>
			</div>
		</div>
	</div>
</div>

<div
	id="send-paste"
	class="overlay modal overlay-open:opacity-100 modal-middle hidden"
	role="dialog"
	tabindex="-1"
>
	<div class="modal-dialog overlay-open:opacity-100 sm:max-w-md">
		<div class="modal-content border-base-content/20 border">
			<div class="modal-header">
				<h1 class="modal-title">{$_('paste_actions.send_to_device.model.header')}</h1>
				<button type="button" class="btn btn-text btn-sm" onclick={() => sendPasteOverlay.close()}>
					✕
				</button>
			</div>
			<div class="modal-body flex flex-col gap-4 p-6">
				{#if senderMasterKey}
					<PasteShareSender
						pasteId={page.params.pasteId as string}
						masterKey={senderMasterKey}
						initialSession={senderSession}
						active={sendPasteOpen}
						oncancel={closeSendPaste}
					/>
				{/if}
			</div>
		</div>
	</div>
</div>

{#if pasteDownloading}
	<Loading />
{:else}
	<div
		class={`flex flex-col gap-4 p-4 pb-24 sm:p-6 md:pb-6 ${localStored?.accessKey && !$rawModeStore ? 'md:grid md:grid-cols-[minmax(0,1fr)_16rem] md:grid-rows-[auto_1fr]' : ''}`}
	>
		{#if localStored && localStored.accessKey && !$rawModeStore}
			<div
				class="card border-base-content/20 flex w-full flex-col gap-4 rounded-lg border p-5 md:col-start-2 md:row-start-2 md:self-start"
			>
				<div class="border-base-content/10 border-b pb-3">
					<button
						type="button"
						class="flex w-full items-center justify-between text-left md:pointer-events-none"
						aria-expanded={settingsOpen}
						onclick={() => (settingsOpen = !settingsOpen)}
					>
						<span class="text-base-content text-lg font-semibold">{$_('paste_owner')}</span>
						<span class="md:hidden" aria-hidden="true">{settingsOpen ? '−' : '+'}</span>
					</button>
				</div>
				<div class={settingsOpen ? 'flex flex-col gap-4 md:contents' : 'hidden md:contents'}>
					<form onsubmit={setName}>
						<label class="label label-text mb-1.5" for="name-paste"
							>{$_('paste_actions.rename.button')}</label
						>
						<div class="flex items-center gap-1">
							<input
								bind:value={pasteName}
								type="text"
								class="input h-9 flex-1 text-sm"
								id="name-paste"
								disabled={!!pendingAction}
							/>
							<button
								type="submit"
								class="btn btn-primary btn-sm"
								disabled={!!pendingAction || !pasteName}
								>{pendingAction === 'rename' ? 'Saving…' : 'Save'}</button
							>
						</div>
					</form>

					<div>
						<label class="label label-text mb-1.5" for="delete-after"
							>{$_('paste_actions.expire.button')}</label
						>
						<Select
							items={pasteDeletionTimes()}
							clearable={false}
							disabled={!!pendingAction}
							bind:value={expireTime}
							onchange={setExpire}
						/>
					</div>

					<div>
						<label class="label label-text mb-1.5" for="lang">{$_('paste_actions.language')}</label>
						<Select
							items={Object.keys(supportedLangs).map((lang) => ({ label: lang, value: lang }))}
							clearable={false}
							disabled={!!pendingAction}
							bind:value={selectedLang}
							onchange={setLang}
							placeholder="Auto-detect language"
						/>
					</div>

					<div class="flex items-center justify-between">
						<span class="label-text">{$_('paste_actions.wrap_words')}</span>
						<input
							type="checkbox"
							class="checkbox checkbox-primary checkbox-sm"
							id="wrap-words"
							bind:checked={preWrap}
							onchange={setPreWrap}
							disabled={!!pendingAction}
						/>
					</div>

					<div class="border-base-content/10 flex flex-col gap-2 border-t pt-3">
						{#if hasPassphrase}
							<div
								id="remove-passphrase-popover"
								class="tooltip --prevent-on-load-init relative w-full"
								bind:this={removePassphrasePopoverElement}
							>
								<div class="tooltip-toggle w-full">
									<button
										type="button"
										class="btn btn-primary btn-sm w-full"
										disabled={!!pendingAction}
										aria-expanded={removePassphraseConfirmOpen}
										aria-controls="remove-passphrase-confirmation"
										onclick={() => (removePassphraseConfirmOpen = !removePassphraseConfirmOpen)}
									>
										<TrashIcon size={16} /> Remove passphrase
									</button>
									{#if removePassphraseConfirmOpen}
										<div
											id="remove-passphrase-confirmation"
											class="tooltip-content"
											style="visibility: visible; opacity: 1; position: absolute; bottom: calc(100% + 0.5rem); right: 0; left: auto; top: auto;"
											role="dialog"
											aria-label="Confirm passphrase removal"
										>
											<div
												class="tooltip-body bg-base-100 border-base-content/15 w-64 rounded-lg border p-4 text-start shadow-lg"
											>
												<p class="text-base-content font-medium">Remove the passphrase?</p>
												<p class="text-base-content/70 mt-1 text-sm">
													Anyone with the paste link will be able to open it.
												</p>
												<div class="mt-4 flex justify-end gap-2">
													<button
														type="button"
														class="btn btn-ghost btn-sm"
														onclick={() => (removePassphraseConfirmOpen = false)}>Cancel</button
													>
													<button
														type="button"
														class="btn btn-error btn-sm"
														onclick={removePassphrase}
														disabled={!!pendingAction}
													>
														{pendingAction === 'passphrase' ? 'Removing…' : 'Remove'}
													</button>
												</div>
											</div>
										</div>
									{/if}
								</div>
							</div>
						{:else}
							<button
								class="btn btn-primary btn-sm w-full"
								onclick={setPassphrase}
								disabled={!!pendingAction}
							>
								<KeyIcon size={16} />
								{$_('paste_actions.passphrase.button')}</button
							>
						{/if}

						<button
							class="btn btn-ghost btn-sm w-full"
							onclick={() => {
								shortcutsOverlay.open();
							}}
						>
							<CommandIcon size={16} /> {$_('shortcuts')}</button
						>

						<div
							id="delete-paste-popover"
							class="tooltip --prevent-on-load-init relative mt-1 w-full"
							bind:this={deletePopoverElement}
						>
							<div class="tooltip-toggle w-full">
								<button
									type="button"
									class="btn btn-error btn-outline btn-sm w-full"
									aria-expanded={deleteConfirmOpen}
									aria-controls="delete-paste-confirmation"
									onclick={() => (deleteConfirmOpen = !deleteConfirmOpen)}
								>
									<TrashIcon size={16} />
									{$_('paste_actions.delete.button')}
								</button>
								{#if deleteConfirmOpen}
									<div
										id="delete-paste-confirmation"
										class="tooltip-content"
										style="visibility: visible; opacity: 1; position: absolute; bottom: calc(100% + 0.5rem); right: 0; left: auto; top: auto;"
										role="dialog"
										aria-label="Confirm paste deletion"
									>
										<div
											class="tooltip-body bg-base-100 border-base-content/15 w-64 rounded-lg border p-4 text-start shadow-lg"
										>
											<p class="text-base-content font-medium">Delete this paste?</p>
											<p class="text-base-content/70 mt-1 text-sm">This cannot be undone.</p>
											<div class="mt-4 flex justify-end gap-2">
												<button
													type="button"
													class="btn btn-ghost btn-sm"
													onclick={() => (deleteConfirmOpen = false)}>Cancel</button
												>
												<button
													type="button"
													class="btn btn-error btn-sm"
													onclick={deletePaste}
													disabled={deleting}
												>
													{deleting ? 'Deleting…' : 'Delete'}
												</button>
											</div>
										</div>
									</div>
								{/if}
							</div>
						</div>
					</div>
				</div>
			</div>
		{/if}

		<div class="contents">
			<div class="min-w-0 md:col-start-1 md:row-start-1">
				{#if !$rawModeStore}
					<div class="mb-4">
						<h1
							class="text-base-content truncate text-xl font-semibold"
							title={pasteName ?? 'Untitled paste'}
						>
							{pasteName ?? 'Untitled paste'}
						</h1>
						<div class="text-base-content/60 mt-1 flex flex-wrap gap-x-3 gap-y-1 text-xs">
							{#if selectedLang}<span>{selectedLang.label}</span>{/if}
							{#if data.created}<span>Created {new Date(data.created).toLocaleDateString()}</span
								>{/if}
							{#if expireTime}<span>Expires: {expireTime.label}</span>{/if}
						</div>
					</div>
				{/if}
				<div class="mb-3 max-w-full">
					<div class="grid auto-rows-fr grid-cols-2 gap-2 sm:flex sm:flex-wrap sm:items-center">
						<button
							type="button"
							class="btn btn-soft btn-sm h-auto min-h-10 min-w-0 whitespace-normal sm:min-h-8"
							onclick={copyCode}
							title={$_('paste_actions.clipboard.button')}
							aria-label={$_('paste_actions.clipboard.button')}
						>
							<svg
								class="h-4 w-4 shrink-0"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								><rect x="9" y="9" width="13" height="13" rx="2" ry="2" /><path
									d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"
								/></svg
							>
							<span class="min-w-0 break-words">{$_('paste_actions.clipboard.button')}</span>
						</button>
						<button
							type="button"
							class="btn btn-soft btn-sm h-auto min-h-10 min-w-0 whitespace-normal sm:min-h-8"
							onclick={downloadPaste}
							title={$_('paste_actions.download.button')}
							aria-label={$_('paste_actions.download.button')}
						>
							<svg
								class="h-4 w-4 shrink-0"
								viewBox="0 0 24 24"
								fill="none"
								stroke="currentColor"
								stroke-width="2"
								><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" /><polyline
									points="7 10 12 15 17 10"
								/><line x1="12" y1="15" x2="12" y2="3" /></svg
							>
							<span class="min-w-0 break-words">{$_('paste_actions.download.button')}</span>
						</button>
						<button
							type="button"
							class="btn btn-soft btn-sm h-auto min-h-10 min-w-0 whitespace-normal sm:min-h-8"
							onclick={sharePaste}
						>
							<ShareIcon size={16} />
							<span class="min-w-0 break-words">{$_('paste_actions.share.button')}</span>
						</button>
						<button
							type="button"
							class="btn btn-soft btn-sm h-auto min-h-10 min-w-0 whitespace-normal sm:min-h-8"
							onclick={() => qrCodeOverlay.open()}
						>
							<QrCodeIcon size={16} />
							<span class="min-w-0 break-words">{$_('paste_actions.qr_code.button')}</span>
						</button>
						<button
							type="button"
							class="btn btn-soft btn-sm h-auto min-h-10 min-w-0 whitespace-normal sm:min-h-8"
							onclick={() => void openSendPaste()}
							title={$_('paste_actions.send_to_device.button')}
							aria-label={$_('paste_actions.send_to_device.button')}
						>
							<SendIcon size={16} />
							<span class="min-w-0 break-words">{$_('paste_actions.send_to_device.button')}</span>
						</button>
						{#if isMarkdown && !$rawModeStore}
							<button
								type="button"
								class="btn btn-soft btn-sm h-auto min-h-10 min-w-0 whitespace-normal sm:min-h-8"
								onclick={() => (showRenderedMarkdown = !showRenderedMarkdown)}
							>
								{showRenderedMarkdown
									? $_('paste_actions.show_code')
									: $_('paste_actions.render_markdown')}
							</button>
						{/if}
						<button
							type="button"
							class="btn btn-soft btn-sm h-auto min-h-10 min-w-0 whitespace-normal sm:min-h-8"
							onclick={() => rawModeStore.set(!$rawModeStore)}
						>
							{$rawModeStore ? $_('paste_actions.exit_raw_mode') : $_('paste_actions.raw_mode')}
						</button>
					</div>
				</div>
			</div>
			<div
				class={$rawModeStore
					? 'min-w-0 overflow-x-auto md:col-start-1 md:row-start-2'
					: 'border-base-content/10 min-w-0 overflow-x-auto rounded-lg border md:col-start-1 md:row-start-2'}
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
