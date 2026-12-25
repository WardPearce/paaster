<script lang="ts">
	import type { Snippet } from 'svelte';
	import { Button, type ButtonVariant } from '#lib/components/ui/button/index.js';
	import * as Popover from '#lib/components/ui/popover/index.js';

	let {
		open = $bindable(false),
		variant,
		title,
		description,
		confirmLabel,
		disabled = false,
		busy = false,
		onconfirm,
		children
	}: {
		open?: boolean;
		variant?: ButtonVariant;
		title: string;
		description: string;
		confirmLabel: string;
		/** Disables the button that opens the popover. */
		disabled?: boolean;
		/** Disables the confirm button while the action runs. */
		busy?: boolean;
		onconfirm: () => void;
		children: Snippet;
	} = $props();
</script>

<Popover.Root bind:open>
	<Popover.Trigger {disabled}>
		{#snippet child({ props })}
			<Button {...props} {variant} class="w-full">
				{@render children()}
			</Button>
		{/snippet}
	</Popover.Trigger>
	<Popover.Content side="top" align="end" class="w-64 p-4">
		<Popover.Header>
			<Popover.Title>{title}</Popover.Title>
			<Popover.Description>{description}</Popover.Description>
		</Popover.Header>
		<div class="mt-2 flex justify-end gap-2">
			<Button variant="ghost" onclick={() => (open = false)}>Cancel</Button>
			<Button variant="destructive" onclick={onconfirm} disabled={busy}>{confirmLabel}</Button>
		</div>
	</Popover.Content>
</Popover.Root>
