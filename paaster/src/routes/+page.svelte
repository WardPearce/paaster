<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { goto } from '$app/navigation';
	import { savePaste } from '#lib/client/paste';
	import { deriveNewKeyFromMaster, secretBoxEncryptFromMaster } from '#lib/client/sodiumWrapped';
	import { getToast } from '#lib/client/toasts';
	import Loading from '#lib/components/Loading.svelte';
	import { CHUNK_SIZE } from '#lib/consts';
	import sodium from 'libsodium-wrappers-sumo';
	import FileDropzone from '#lib/components/FileDropzone.svelte';
	import { _ } from '#lib/i18n/index';
	import { get } from 'svelte/store';
	import { resolve } from '$app/paths';
	import KeyboardIcon from '@lucide/svelte/icons/keyboard';
	import PasteShareReceiver from '#lib/components/PasteShareReceiver.svelte';

	let codeTextArea: HTMLTextAreaElement | undefined = $state();
	let pasteUploading = $state(false);
	let showReceivePaste = $state(false);

	async function onFileDropped(file: File) {
		let contents: string;
		try {
			contents = await file.text();
		} catch {
			// Folders are dropped as files that can't be read.
			getToast().error(get(_)('upload_failed'));
			return;
		}

		await uploadPaste(contents, file.name);
	}

	async function onCodePasted() {
		if (!codeTextArea) return;
		await uploadPaste(codeTextArea.value);
	}

	async function uploadPaste(rawCode: string, codeName?: string) {
		if (rawCode.length === 0) {
			getToast().error(get(_)('empty_paste'));
			return;
		}

		pasteUploading = true;
		await sodium.ready;

		const rawMasterKey = sodium.randombytes_buf(32);

		const pasteKey = deriveNewKeyFromMaster(
			sodium.crypto_secretstream_xchacha20poly1305_KEYBYTES,
			rawMasterKey
		);

		const { state, header } = sodium.crypto_secretstream_xchacha20poly1305_init_push(
			pasteKey.rawKey
		);

		const formData = new FormData();
		formData.append('codeHeader', sodium.to_base64(header));
		formData.append('codeKeySalt', sodium.to_base64(pasteKey.salt));

		if (codeName && codeName.length > 0) {
			const codeNameEncrypted = secretBoxEncryptFromMaster(
				new TextEncoder().encode(codeName),
				rawMasterKey
			);

			formData.append('codeName', sodium.to_base64(codeNameEncrypted.data.value));
			formData.append('codeNameNonce', sodium.to_base64(codeNameEncrypted.data.nonce));
			formData.append('codeNameKeySalt', sodium.to_base64(codeNameEncrypted.key.salt));
		}

		const createPasteResp = await fetch('/api/paste', { method: 'POST', body: formData });
		if (!createPasteResp.ok) {
			pasteUploading = false;
			try {
				getToast().error(await createPasteResp.json());
			} catch {
				getToast().error(get(_)('upload_failed'));
			}
			return;
		}
		const createPasteJson = await createPasteResp.json();

		const pasteId = createPasteJson.pasteId;
		const accessKey = createPasteJson.accessKey;
		const maxUploadSize = createPasteJson.maxUploadSize;

		if (rawCode.length > maxUploadSize) {
			pasteUploading = false;
			getToast().error(get(_)('paste_size_too_large'));
			return;
		}

		let rawProcessedLength = 0;
		const totalChunks = Math.ceil(rawCode.length / CHUNK_SIZE);

		for (let i = 0; i < rawCode.length; i += CHUNK_SIZE) {
			let rawNonEncodedChunk = rawCode.substring(i, i + CHUNK_SIZE);

			rawProcessedLength += rawNonEncodedChunk.length;

			let rawChunk = new TextEncoder().encode(rawNonEncodedChunk);

			const tag =
				rawProcessedLength >= rawCode.length
					? sodium.crypto_secretstream_xchacha20poly1305_TAG_FINAL
					: sodium.crypto_secretstream_xchacha20poly1305_TAG_MESSAGE;

			const encryptedChunk = sodium.crypto_secretstream_xchacha20poly1305_push(
				state,
				rawChunk,
				null,
				tag
			);

			const chunkForm = new FormData();
			chunkForm.append('chunkIndex', (i / CHUNK_SIZE).toString());
			chunkForm.append('totalChunks', totalChunks.toString());
			chunkForm.append(
				'data',
				new File([new Uint8Array(encryptedChunk)], `chunk_${i / CHUNK_SIZE}`, {
					type: 'application/octet-stream'
				})
			);

			const chunkResp = await fetch(`/api/paste/${pasteId}/chunks`, {
				method: 'POST',
				headers: { Authorization: `Bearer ${accessKey}` },
				body: chunkForm
			});
			if (!chunkResp.ok) {
				pasteUploading = false;
				try {
					getToast().error(await chunkResp.json());
				} catch {
					getToast().error(get(_)('upload_failed'));
				}
				return;
			}
		}

		const rawMasterKeyB64 = sodium.to_base64(rawMasterKey);

		await savePaste(
			createPasteJson.pasteId,
			createPasteJson.accessKey,
			rawMasterKeyB64,
			new Date(),
			codeName
		);

		goto(resolve(`/[pasteId]#${rawMasterKeyB64}`, { pasteId: createPasteJson.pasteId }));
	}
</script>

{#if pasteUploading}
	<Loading />
{:else}
	<div class="flex flex-col p-4 sm:p-6">
		{#if showReceivePaste}
			<div class="border-border bg-foreground/5 mb-4 rounded-xl border p-4">
				<div class="mb-2 flex items-center justify-between">
					<h2 class="text-foreground text-sm font-semibold">
						{$_('quickShare.receiveTitle')}
					</h2>
					<Button variant="secondary" size="sm" onclick={() => (showReceivePaste = false)}>
						✕
					</Button>
				</div>
				<p class="text-muted-foreground mb-4 text-sm">{$_('quickShare.receiveSubtitle')}</p>
				<PasteShareReceiver />
			</div>
		{:else}
			<button
				type="button"
				class="text-muted-foreground hover:text-foreground hover:border-foreground/30 border-border mb-4 inline-flex items-center gap-2 self-start rounded-lg border px-3 py-1.5 text-xs font-medium transition-colors"
				onclick={() => (showReceivePaste = true)}
			>
				<KeyboardIcon size={14} />
				{$_('quickShare.receive')}
			</button>
		{/if}
		<FileDropzone onfile={onFileDropped}>
			{#snippet children({ dragging })}
				<textarea
					oninput={onCodePasted}
					bind:this={codeTextArea}
					autofocus
					class="placeholder:text-foreground/25 focus:border-primary block h-[90vh] w-full resize-none rounded-xl border-2 bg-transparent p-6 font-mono text-base leading-relaxed transition-colors focus:outline-none {dragging
						? 'border-primary bg-primary/5 border-dashed'
						: 'border-border'}"
					placeholder={$_('create.input')}></textarea>
			{/snippet}
		</FileDropzone>
	</div>
{/if}
