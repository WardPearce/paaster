<script lang="ts">
	import * as Select from '#lib/components/ui/select/index.js';
	import { pasteDeletionTimes } from '#lib/client/paste';

	let {
		value,
		onchange,
		id,
		disabled = false,
		'aria-label': ariaLabel
	}: {
		value: number | undefined;
		onchange: (value: number) => void;
		id?: string;
		disabled?: boolean;
		'aria-label'?: string;
	} = $props();

	const items = pasteDeletionTimes().map((time) => ({
		value: time.value.toString(),
		label: time.label
	}));

	const selected = $derived(items.find((item) => item.value === value?.toString()));
</script>

<Select.Root
	type="single"
	{items}
	{disabled}
	bind:value={() => selected?.value ?? '', (next) => onchange(Number(next))}
>
	<Select.Trigger {id} class="w-full" aria-label={ariaLabel}>
		{selected?.label}
	</Select.Trigger>
	<Select.Content class="max-h-72">
		{#each items as item (item.value)}
			<Select.Item value={item.value} label={item.label} />
		{/each}
	</Select.Content>
</Select.Root>
