<script lang="ts">
	import { Button } from '#lib/components/ui/button/index.js';
	import { relativeDate } from '#lib/client/date';
	import { localDb, type Paste } from '#lib/client/dexie';
	import { deletePaste } from '#lib/client/paste';
	import { secretBoxDecryptFromMaster } from '#lib/client/sodiumWrapped';
	import { authStore } from '#lib/client/stores';
	import sodium from 'libsodium-wrappers-sumo';
	import { get } from 'svelte/store';
	import { _ } from '#lib/i18n/index';
	import FileTextIcon from '@lucide/svelte/icons/file-text';
	import TrashIcon from '@lucide/svelte/icons/trash';
	import { SvelteSet } from 'svelte/reactivity';
	import { PASTE_PAGE_SIZE } from '#lib/consts';
	import { onMount } from 'svelte';

	let { data } = $props();

	let bookmarkedPastes: Paste[] = $state([]);
	let hasMore = $state(false);
	let offset = $state(PASTE_PAGE_SIZE);
	let loadingMore = $state(false);
	let loaded = $state(false);
	let sentinel = $state<HTMLDivElement | null>(null);

	onMount(() => {
		authStore.subscribe((auth) => {
			if (!auth) {
				localDb.pastes
					.orderBy('created')
					.reverse()
					.toArray()
					.then((results) => {
						bookmarkedPastes = results;
						hasMore = false;
						loaded = true;
					});
				return;
			}

			if (!data.pastes) {
				loaded = true;
				return;
			}

			sodium.ready.then(async () => {
				const rawEncryptionKey = sodium.from_base64(auth.encryptionKey);

				const decrypted = data.pastes.map((p) => decryptPaste(p, rawEncryptionKey));
				const all = [...decrypted];

				const localPastes = await localDb.pastes.orderBy('created').reverse().toArray();
				const seen = new SvelteSet(decrypted.map((paste) => paste.id));
				for (const paste of localPastes) {
					if (!seen.has(paste.id)) {
						all.push(paste);
						seen.add(paste.id);
					}
				}

				bookmarkedPastes = all;
				hasMore = data.hasMore;
				loaded = true;
			});
		});
	});

	interface PasteData {
		paste: { id: string; key: string; nonce: string };
		accessKey: { key: string; nonce: string };
		name: { value: string; nonce: string; keySalt: string } | null;
		created: string | Date;
	}

	function decryptPaste(paste: PasteData, rawEncryptionKey: Uint8Array): Paste {
		const rawPasteKey = sodium.crypto_secretbox_open_easy(
			sodium.from_base64(paste.paste.key),
			sodium.from_base64(paste.paste.nonce),
			rawEncryptionKey
		);
		const rawAccessKey = sodium.crypto_secretbox_open_easy(
			sodium.from_base64(paste.accessKey.key),
			sodium.from_base64(paste.accessKey.nonce),
			rawEncryptionKey
		);

		let name: string | undefined;
		if (paste.name?.value && paste.name?.nonce && paste.name?.keySalt) {
			try {
				const decrypted = secretBoxDecryptFromMaster(
					{
						value: sodium.from_base64(paste.name.value),
						nonce: sodium.from_base64(paste.name.nonce)
					},
					{ value: rawPasteKey, salt: sodium.from_base64(paste.name.keySalt) }
				);
				name = new TextDecoder().decode(decrypted.rawData);
			} catch {}
		}

		return {
			id: paste.paste.id,
			accessKey: sodium.to_base64(rawAccessKey),
			masterKey: sodium.to_base64(rawPasteKey),
			created: new Date(paste.created),
			name
		};
	}

	async function loadMore() {
		if (loadingMore || !hasMore) return;

		const auth = get(authStore);
		if (!auth) {
			hasMore = false;
			return;
		}

		loadingMore = true;

		try {
			const response = await fetch(`/api/paste?offset=${offset}`);
			const result = await response.json();

			if (!result.pastes || result.pastes.length === 0) {
				hasMore = false;
				return;
			}

			const rawEncryptionKey = sodium.from_base64(auth.encryptionKey);

			const decrypted = result.pastes.map((paste: PasteData) =>
				decryptPaste(paste, rawEncryptionKey)
			);
			const seen = new Set(bookmarkedPastes.map((paste) => paste.id));
			const fresh = decrypted.filter((paste: Paste) => !seen.has(paste.id));
			bookmarkedPastes = [...bookmarkedPastes, ...fresh];

			offset += result.pastes.length;
			hasMore = result.hasMore;
		} catch {
			hasMore = false;
		} finally {
			loadingMore = false;
		}
	}

	$effect(() => {
		const node = sentinel;
		if (!node) return;

		const observer = new IntersectionObserver(
			(entries) => {
				if (entries.some((entry) => entry.isIntersecting)) {
					loadMore();
				}
			},
			{ rootMargin: '200px' }
		);

		observer.observe(node);

		return () => observer.disconnect();
	});

	async function onPasteDelete(pasteId: string, accessKey?: string) {
		await deletePaste(pasteId, accessKey);

		bookmarkedPastes = bookmarkedPastes.filter((value) => {
			return value.id !== pasteId;
		});
	}
</script>

<div class="px-4 py-6 sm:px-6">
	{#if !loaded}
		<div class="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-3">
			{#each [0, 1, 2, 3, 4, 5] as i (i)}
				<div class="bg-background border-border animate-pulse rounded-xl border p-5">
					<div class="bg-foreground/10 mb-2 h-5 w-3/4 rounded"></div>
					<div class="bg-foreground/10 mb-4 h-4 w-1/3 rounded"></div>
					<div class="flex items-center gap-2">
						<div class="bg-foreground/10 h-9 w-full rounded-lg"></div>
						<div class="bg-foreground/10 h-9 w-9 rounded-lg"></div>
					</div>
				</div>
			{/each}
		</div>
	{:else if bookmarkedPastes.length > 0}
		<div class="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-3">
			{#each bookmarkedPastes as paste (paste.id)}
				<div
					class="bg-background border-border hover:border-foreground/30 flex flex-col justify-between rounded-xl border p-5 transition-all hover:shadow-sm"
				>
					<div>
						<h3 class="break-text text-base leading-tight font-medium">
							{paste.name || paste.id}
						</h3>
						<p class="text-muted-foreground mt-1.5 text-sm">
							{relativeDate(paste.created)}
						</p>
					</div>
					<div class="mt-4 flex items-center gap-2">
						<Button href={`/${paste.id}#${paste.masterKey}`} class="flex-1">
							{$_('paste_actions.open')}
						</Button>
						{#if paste.accessKey}
							<Button
								onclick={async () => await onPasteDelete(paste.id, paste.accessKey)}
								variant="secondary"
								size="icon"
							>
								<TrashIcon size={18} />
							</Button>
						{/if}
					</div>
				</div>
			{/each}
		</div>

		{#if hasMore}
			<div bind:this={sentinel} class="mt-3 min-h-4" aria-hidden="true">
				{#if loadingMore}
					<div class="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-3">
						{#each Array(3) as _, i (i)}
							<div class="bg-background border-border animate-pulse rounded-xl border p-5">
								<div class="bg-foreground/10 mb-2 h-5 w-3/4 rounded"></div>
								<div class="bg-foreground/10 mb-4 h-4 w-1/3 rounded"></div>
								<div class="flex items-center gap-2">
									<div class="bg-foreground/10 h-9 w-full rounded-lg"></div>
									<div class="bg-foreground/10 h-9 w-9 rounded-lg"></div>
								</div>
							</div>
						{/each}
					</div>
				{/if}
			</div>
		{/if}
	{:else}
		<div class="flex flex-col items-center justify-center py-20">
			<FileTextIcon class="text-foreground/20 size-16" />
			<p class="text-muted-foreground mt-4 text-lg">{$_('no_saved_pastes')}</p>
		</div>
	{/if}
</div>
