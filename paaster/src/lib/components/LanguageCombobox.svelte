<script lang="ts">
	import ChevronsUpDownIcon from '@lucide/svelte/icons/chevrons-up-down';
	import { Button } from '#lib/components/ui/button/index.js';
	import * as Command from '#lib/components/ui/command/index.js';
	import * as Popover from '#lib/components/ui/popover/index.js';

	let {
		languages,
		value,
		onchange,
		id,
		disabled = false
	}: {
		languages: string[];
		value: string | undefined;
		onchange: (language: string) => void;
		id?: string;
		disabled?: boolean;
	} = $props();

	let open = $state(false);

	function select(language: string) {
		open = false;
		if (language !== value) onchange(language);
	}
</script>

<Popover.Root bind:open>
	<Popover.Trigger {id} {disabled}>
		{#snippet child({ props })}
			<Button
				{...props}
				variant="outline"
				class="border-input w-full justify-between font-normal"
				role="combobox"
				aria-expanded={open}
			>
				<span class={['truncate', !value && 'text-muted-foreground']}>
					{value ?? 'Auto-detect language'}
				</span>
				<ChevronsUpDownIcon class="text-muted-foreground" />
			</Button>
		{/snippet}
	</Popover.Trigger>
	<Popover.Content class="w-(--bits-popover-anchor-width) min-w-52 p-0">
		<Command.Root>
			<Command.Input placeholder="Search languages" />
			<Command.List>
				<Command.Empty>No language found.</Command.Empty>
				<Command.Group>
					{#each languages as language (language)}
						<Command.Item
							value={language}
							data-checked={language === value}
							onSelect={() => select(language)}
						>
							{language}
						</Command.Item>
					{/each}
				</Command.Group>
			</Command.List>
		</Command.Root>
	</Popover.Content>
</Popover.Root>
