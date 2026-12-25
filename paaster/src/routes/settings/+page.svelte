<script lang="ts">
	import * as Card from '#lib/components/ui/card/index.js';
	import * as Alert from '#lib/components/ui/alert/index.js';
	import ExpirySelect from '#lib/components/ExpirySelect.svelte';
	import { Button } from '#lib/components/ui/button/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import { Label } from '#lib/components/ui/label/index.js';
	import { goto } from '$app/navigation';
	import { localDb } from '#lib/client/dexie';
	import { secretBoxEncryptFromMaster } from '#lib/client/sodiumWrapped';
	import { authStore, themeStore } from '#lib/client/stores';
	import { setTheme } from '#lib/client/theme';
	import Loading from '#lib/components/Loading.svelte';
	import QrCode from '#lib/components/QrCode.svelte';
	import { THEMES } from '#lib/consts';
	import * as comlink from 'comlink';
	import sodium from 'libsodium-wrappers-sumo';
	import { onDestroy, onMount } from 'svelte';
	import { _ } from '#lib/i18n/index';
	import { relativeDate } from '#lib/client/date';
	import { get } from 'svelte/store';
	import { resolve } from '$app/paths';

	let { data }: { data: { expireAfter: number; username: string } } = $props();

	let worker: Worker | undefined;
	let derivePassword:
		((rawPassword: string, passwordSalt: Uint8Array) => Promise<Uint8Array>) | undefined;

	let errorMsg: string | undefined = $state();
	let isLoading = $state(false);

	let rawCurrentPassword: string | undefined = $state();
	let rawPasswordReset: string | undefined = $state();

	let deletePassword: string | undefined = $state();
	let accountDeleteConfirm: string | undefined = $state();
	const accountDeletionConfirmText = get(_)('account.deleteConfirmContent');

	async function deriveCurrentServerSidePassword(password: string): Promise<string> {
		const resp = await fetch(`/api/account/${data.username}/public`);
		if (!resp.ok) throw new Error('Failed to fetch account info');
		const saltJson = await resp.json();
		const masterPassword = await derivePassword!(
			password,
			sodium.from_base64(saltJson.masterPasswordSalt)
		);
		const serverSidePw = sodium.crypto_pwhash(
			32,
			masterPassword,
			sodium.from_base64(saltJson.serverSide.salt),
			sodium.crypto_pwhash_OPSLIMIT_INTERACTIVE,
			sodium.crypto_pwhash_MEMLIMIT_INTERACTIVE,
			sodium.crypto_pwhash_ALG_DEFAULT
		);
		return sodium.to_base64(serverSidePw);
	}

	// svelte-ignore state_referenced_locally
	let defaultExpiry = $state(data.expireAfter);

	let twoFactorSecret: string | undefined = $state();
	let twoFactorURI: string | undefined = $state();
	let twoFactorVerified = $state(false);
	let twoFactorLoading = $state(false);
	let secretCopied = $state(false);
	let twoFactorToken = $state('');
	let twoFactorVerifyError: string | undefined = $state();
	let twoFactorPassword = $state('');
	let showTwoFactorPassword = $state(false);
	let twoFactorAction: 'enable' | 'disable' | null = $state(null);

	let sessions: {
		id: string;
		sessionId: string;
		current: boolean;
		created: string;
		lastUsed: string;
		expiresAt: string;
	}[] = $state([]);
	let revokingSession: string | null = $state(null);

	async function loadSessions() {
		const resp = await fetch('/api/account/sessions');
		if (resp.ok) {
			const data = await resp.json();
			sessions = data.sessions;
		}
	}

	async function revokeSession(id: string) {
		revokingSession = id;
		const payload = new FormData();
		payload.append('id', id);
		const resp = await fetch('/api/account/sessions', { method: 'DELETE', body: payload });
		if (resp.ok) {
			sessions = sessions.filter((s) => s.id !== id);
		}
		revokingSession = null;
	}

	onMount(async () => {
		worker = new Worker(new URL('../../workers/derivePassword.ts', import.meta.url), {
			type: 'module'
		});
		const workerApi = comlink.wrap(worker);

		// @ts-ignore
		derivePassword = workerApi.derivePassword;

		const resp = await fetch('/api/account/2fa');
		if (resp.ok) {
			const { secret, uri, verified } = await resp.json();
			twoFactorSecret = secret;
			twoFactorURI = uri;
			twoFactorVerified = verified;
		}

		await loadSessions();
	});

	onDestroy(() => {
		if (worker) {
			worker.terminate();
		}
	});

	async function changePassword(event: Event) {
		event.preventDefault();

		isLoading = true;

		const auth = get(authStore);

		if (!derivePassword || !rawCurrentPassword || !rawPasswordReset || !auth) return;

		await sodium.ready;

		await localDb.accounts.clear();

		errorMsg = undefined;

		let currentServerSidePassword: string;
		try {
			currentServerSidePassword = await deriveCurrentServerSidePassword(rawCurrentPassword);
		} catch {
			errorMsg = 'Failed to verify current password';
			isLoading = false;
			return;
		}

		const masterPasswordSalt = sodium.randombytes_buf(sodium.crypto_pwhash_SALTBYTES);

		const masterPassword = await derivePassword(rawPasswordReset, masterPasswordSalt);

		const serverSideSalt = sodium.randombytes_buf(sodium.crypto_pwhash_SALTBYTES);

		const serverSidePassword = sodium.crypto_pwhash(
			32,
			masterPassword,
			serverSideSalt,
			sodium.crypto_pwhash_OPSLIMIT_INTERACTIVE,
			sodium.crypto_pwhash_MEMLIMIT_INTERACTIVE,
			sodium.crypto_pwhash_ALG_DEFAULT
		);

		const createAccountPayload = new FormData();
		createAccountPayload.append('currentServerSidePassword', currentServerSidePassword);
		createAccountPayload.append('serverSideSalt', sodium.to_base64(serverSideSalt));
		createAccountPayload.append('serverSidePassword', sodium.to_base64(serverSidePassword));

		createAccountPayload.append('masterPasswordSalt', sodium.to_base64(masterPasswordSalt));

		const rawEncryptionKey = sodium.from_base64(auth.encryptionKey);
		const encryptionKey = secretBoxEncryptFromMaster(rawEncryptionKey, masterPassword);

		createAccountPayload.append('encryptionKey', sodium.to_base64(encryptionKey.data.value));
		createAccountPayload.append('encryptionKeyNonce', sodium.to_base64(encryptionKey.data.nonce));
		createAccountPayload.append('encryptionKeyKeySalt', sodium.to_base64(encryptionKey.key.salt));

		const passwordResetResp = await fetch('/api/account/passwordReset', {
			method: 'POST',
			body: createAccountPayload
		});
		if (passwordResetResp.ok) {
			const createAccountJson = await passwordResetResp.json();

			const toStore = {
				id: createAccountJson.userId,
				encryptionKey: sodium.to_base64(rawEncryptionKey)
			};

			if ((await localDb.accounts.count()) > 0) await localDb.accounts.add(toStore);

			authStore.set(toStore);

			goto(resolve('/'), { replaceState: true });
		} else {
			try {
				errorMsg = (await passwordResetResp.json()).message;
			} catch {
				errorMsg = await passwordResetResp.text();
			}
		}

		isLoading = false;
	}

	async function deleteAccount(event: Event) {
		event.preventDefault();

		if (accountDeleteConfirm !== accountDeletionConfirmText || !deletePassword) return;

		isLoading = true;

		errorMsg = undefined;

		let currentServerSidePassword: string;
		try {
			currentServerSidePassword = await deriveCurrentServerSidePassword(deletePassword);
		} catch {
			errorMsg = 'Failed to verify password';
			isLoading = false;
			return;
		}

		const payload = new FormData();
		payload.append('serverSidePassword', currentServerSidePassword);

		const deleteAccountResp = await fetch('/api/account/delete', {
			method: 'DELETE',
			body: payload
		});
		if (deleteAccountResp.ok) {
			await localDb.accounts.clear();
			authStore.set(undefined);
			goto(resolve('/'), { replaceState: true });
		} else {
			try {
				errorMsg = (await deleteAccountResp.json()).message;
			} catch {
				errorMsg = await deleteAccountResp.text();
			}
		}

		isLoading = false;
	}

	async function setDefaultPasteExpiry(expireAfter: number) {
		defaultExpiry = expireAfter;

		const payload = new FormData();
		payload.append('expireAfter', expireAfter.toString());

		await fetch('/api/account/defaults', { method: 'POST', body: payload });
	}

	async function enable2FA() {
		if (!twoFactorPassword) {
			twoFactorAction = 'enable';
			showTwoFactorPassword = true;
			return;
		}

		twoFactorLoading = true;

		let serverSidePassword: string;
		try {
			serverSidePassword = await deriveCurrentServerSidePassword(twoFactorPassword);
		} catch {
			twoFactorLoading = false;
			return;
		}

		const payload = new FormData();
		payload.append('serverSidePassword', serverSidePassword);

		const resp = await fetch('/api/account/2fa', { method: 'POST', body: payload });
		if (resp.ok) {
			const { secret, uri } = await resp.json();
			twoFactorSecret = secret;
			twoFactorURI = uri;
			twoFactorToken = '';
			twoFactorVerifyError = undefined;
			showTwoFactorPassword = false;
			twoFactorPassword = '';
			twoFactorAction = null;
		}
		twoFactorLoading = false;
	}

	async function verify2FA(event: Event) {
		event.preventDefault();
		twoFactorLoading = true;
		twoFactorVerifyError = undefined;

		const payload = new FormData();
		payload.append('token', twoFactorToken);

		const resp = await fetch('/api/account/2fa/verify', { method: 'POST', body: payload });
		if (resp.ok) {
			twoFactorVerified = true;
			twoFactorToken = '';
		} else {
			twoFactorVerifyError = get(_)('account.twoFactor.invalidCode');
		}
		twoFactorLoading = false;
	}

	async function cancel2FASetup() {
		await fetch('/api/account/2fa', { method: 'DELETE' });
		twoFactorSecret = undefined;
		twoFactorURI = undefined;
		twoFactorToken = '';
		twoFactorVerifyError = undefined;
		showTwoFactorPassword = false;
		twoFactorPassword = '';
		twoFactorAction = null;
	}

	async function disable2FA() {
		if (!twoFactorPassword) {
			twoFactorAction = 'disable';
			showTwoFactorPassword = true;
			return;
		}

		twoFactorLoading = true;

		let serverSidePassword: string;
		try {
			serverSidePassword = await deriveCurrentServerSidePassword(twoFactorPassword);
		} catch {
			twoFactorLoading = false;
			return;
		}

		const payload = new FormData();
		payload.append('serverSidePassword', serverSidePassword);

		const resp = await fetch('/api/account/2fa', { method: 'DELETE', body: payload });
		if (resp.ok) {
			twoFactorSecret = undefined;
			twoFactorURI = undefined;
			twoFactorVerified = false;
			showTwoFactorPassword = false;
			twoFactorPassword = '';
			twoFactorAction = null;
		}
		twoFactorLoading = false;
	}

	async function copySecret() {
		if (twoFactorSecret) {
			await navigator.clipboard.writeText(twoFactorSecret);
			secretCopied = true;
			setTimeout(() => {
				secretCopied = false;
			}, 2000);
		}
	}
</script>

{#if isLoading}
	<Loading />
{:else}
	<div class="mx-auto max-w-2xl space-y-8 px-4 py-8 sm:px-6">
		<Card.Root>
			<Card.Content>
				<h2 class="text-foreground text-xl font-semibold">{$_('themes')}</h2>
				<div class="mt-4 max-h-32 overflow-y-auto rounded-lg">
					<div class="grid grid-cols-3 gap-3 sm:grid-cols-4 md:grid-cols-5 lg:grid-cols-6">
						{#each THEMES as theme (theme)}
							<div class="flex flex-col items-center gap-1">
								<div
									data-theme={theme}
									onclick={async () => await setTheme(theme)}
									role="presentation"
									class={'bg-background text-foreground w-full cursor-pointer rounded-xl border p-3 transition hover:scale-105 ' +
										($themeStore === theme
											? 'border-primary shadow-primary/20 shadow-md'
											: 'border-border hover:border-foreground/30')}
								>
									<div class="flex flex-wrap gap-1">
										<div class="bg-primary h-3 w-5 rounded-full"></div>
										<div class="bg-brand-secondary h-3 w-5 rounded-full"></div>
										<div class="bg-brand-accent h-3 w-5 rounded-full"></div>
										<div class="bg-success h-3 w-5 rounded-full"></div>
										<div class="bg-destructive h-3 w-5 rounded-full"></div>
										<div class="bg-warning h-3 w-5 rounded-full"></div>
										<div class="bg-info h-3 w-5 rounded-full"></div>
									</div>
								</div>
								<span class="text-muted-foreground text-xs font-medium capitalize">{theme}</span>
							</div>
						{/each}
					</div>
				</div>
			</Card.Content>
		</Card.Root>

		<Card.Root>
			<Card.Content>
				<h2 class="text-foreground text-xl font-semibold">{$_('defaultPasteExpiry')}</h2>
				<div class="mt-4 max-w-xs">
					<ExpirySelect
						value={defaultExpiry}
						onchange={setDefaultPasteExpiry}
						aria-label={$_('defaultPasteExpiry')}
					/>
				</div>
			</Card.Content>
		</Card.Root>

		{#if errorMsg}
			<Alert.Root variant="destructive">
				{errorMsg}
			</Alert.Root>
		{/if}

		<Card.Root>
			<Card.Content>
				<h2 class="text-foreground text-xl font-semibold">{$_('account.passwordReset')}</h2>
				<form onsubmit={changePassword} class="mt-4 max-w-sm space-y-4">
					<div>
						<Label class="mb-2" for="current-password">{$_('account.currentPassword')}</Label>
						<Input bind:value={rawCurrentPassword} type="password" id="current-password" required />
					</div>
					<div>
						<Label class="mb-2" for="new-password">{$_('account.newPassword')}</Label>
						<Input bind:value={rawPasswordReset} type="password" id="new-password" required />
					</div>
					<Button type="submit" size="lg">{$_('account.changePassword')}</Button>
				</form>
			</Card.Content>
		</Card.Root>

		<Card.Root>
			<Card.Content>
				<h2 class="text-foreground text-xl font-semibold">{$_('account.twoFactor.title')}</h2>
				{#if showTwoFactorPassword}
					<div class="mt-4 max-w-xs space-y-3">
						<p class="text-muted-foreground text-sm">
							{twoFactorAction === 'enable'
								? $_('account.twoFactor.enterPasswordEnable')
								: $_('account.twoFactor.enterPasswordDisable')}
						</p>
						<Label class="mb-2" for="two-factor-password">{$_('account.password')}</Label>
						<Input bind:value={twoFactorPassword} type="password" id="two-factor-password" />
						<div class="flex gap-2">
							<Button
								size="lg"
								onclick={twoFactorAction === 'enable' ? enable2FA : disable2FA}
								disabled={twoFactorLoading || !twoFactorPassword}
							>
								{$_('account.confirm')}
							</Button>
							<Button
								variant="ghost"
								size="lg"
								onclick={() => {
									showTwoFactorPassword = false;
									twoFactorPassword = '';
									twoFactorAction = null;
								}}
							>
								{$_('account.cancel')}
							</Button>
						</div>
					</div>
				{:else if twoFactorVerified}
					<p class="text-muted-foreground mt-2 text-sm">{$_('account.twoFactor.enabled')}</p>
					<div class="mt-4">
						<Button
							variant="destructive"
							size="lg"
							onclick={disable2FA}
							disabled={twoFactorLoading}
						>
							{$_('account.twoFactor.disable')}
						</Button>
					</div>
				{:else if twoFactorSecret && twoFactorURI}
					<p class="text-muted-foreground mt-2 text-sm">{$_('account.twoFactor.description')}</p>
					<div class="mt-4 flex justify-center">
						<QrCode data={twoFactorURI} width={200} height={200} />
					</div>
					<div class="mt-4 flex items-center gap-2">
						<span class="text-muted-foreground text-sm">{$_('account.twoFactor.secret')}:</span>
						<code class="bg-muted rounded px-2 py-1 font-mono text-sm">{twoFactorSecret}</code>
						<Button variant="secondary" size="sm" onclick={copySecret}>
							{secretCopied ? $_('account.twoFactor.copied') : $_('account.twoFactor.copy')}
						</Button>
					</div>
					<form onsubmit={verify2FA} class="mt-4 max-w-xs space-y-3">
						<p class="text-muted-foreground text-sm">{$_('account.twoFactor.enterCode')}</p>
						<Input
							bind:value={twoFactorToken}
							type="text"
							maxlength={6}
							placeholder="000000"
							inputmode="numeric"
							pattern="[0-9]*"
						/>
						{#if twoFactorVerifyError}
							<Alert.Root variant="destructive">
								{twoFactorVerifyError}
							</Alert.Root>
						{/if}
						<div class="flex gap-2">
							<Button
								size="lg"
								type="submit"
								disabled={twoFactorLoading || twoFactorToken.length !== 6}
							>
								{$_('account.twoFactor.verify')}
							</Button>
							<Button
								variant="ghost"
								size="lg"
								onclick={cancel2FASetup}
								disabled={twoFactorLoading}
							>
								{$_('account.twoFactor.cancelSetup')}
							</Button>
						</div>
					</form>
				{:else}
					<p class="text-muted-foreground mt-2 text-sm">{$_('account.twoFactor.notConfigured')}</p>
					<div class="mt-4">
						<Button size="lg" onclick={enable2FA} disabled={twoFactorLoading}>
							{$_('account.twoFactor.enable')}
						</Button>
					</div>
				{/if}
			</Card.Content>
		</Card.Root>

		<Card.Root>
			<Card.Content>
				<h2 class="text-foreground text-xl font-semibold">{$_('sessions.title')}</h2>
				<div class="mt-4 space-y-3">
					{#each sessions as session (session.id)}
						<div
							class="border-border flex items-center justify-between rounded-lg border p-3 {session.current
								? 'border-primary/30'
								: ''}"
						>
							<div class="min-w-0 flex-1">
								<p class="text-foreground font-medium">
									{session.current
										? `${$_('sessions.current')} (${session.sessionId})`
										: session.sessionId}
								</p>
								<div class="text-muted-foreground mt-0.5 space-y-0.5 text-xs">
									<p>{$_('sessions.created', { date: relativeDate(session.created) })}</p>
									<p>{$_('sessions.lastUsed', { date: relativeDate(session.lastUsed) })}</p>
									<p>{$_('sessions.expires', { date: relativeDate(session.expiresAt) })}</p>
								</div>
							</div>
							{#if !session.current}
								<Button
									variant="destructive"
									size="sm"
									disabled={revokingSession === session.id}
									onclick={() => revokeSession(session.id)}
								>
									{revokingSession === session.id ? $_('sessions.revoking') : $_('sessions.revoke')}
								</Button>
							{/if}
						</div>
					{/each}
					{#if sessions.length === 0}
						<p class="text-muted-foreground text-sm">{$_('sessions.noOtherSessions')}</p>
					{/if}
				</div>
			</Card.Content>
		</Card.Root>

		<Card.Root>
			<Card.Content>
				<h2 class="text-foreground text-xl font-semibold">{$_('account.deleteAccount')}</h2>
				<form onsubmit={deleteAccount} class="mt-4 max-w-sm space-y-4">
					<div>
						<Label class="mb-2" for="delete-password">{$_('account.password')}</Label>
						<Input bind:value={deletePassword} type="password" id="delete-password" required />
					</div>
					<div>
						<Label class="mb-2" for="username">
							{$_('account.deleteConfirm', {
								content: accountDeletionConfirmText
							})}
						</Label>
						<Input
							bind:value={accountDeleteConfirm}
							type="text"
							id="username"
							class={accountDeleteConfirm === accountDeletionConfirmText
								? 'border-success'
								: accountDeleteConfirm && 'border-warning'}
						/>
					</div>
					<Button
						type="submit"
						variant="destructive"
						size="lg"
						disabled={accountDeleteConfirm !== accountDeletionConfirmText || !deletePassword}
					>
						{$_('account.deleteAccount')}
					</Button>
				</form>
			</Card.Content>
		</Card.Root>
	</div>
{/if}
