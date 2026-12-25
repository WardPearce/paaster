<script lang="ts">
	import { PinInput as PinInputPrimitive } from 'bits-ui';
	import { cn } from '#lib/utils.js';

	let {
		ref = $bindable(null),
		inputRef = $bindable(null),
		value = $bindable(''),
		maxlength,
		groupSize = maxlength,
		class: className,
		...restProps
	}: Omit<PinInputPrimitive.RootProps, 'children'> & {
		/** Number of cells shown before each separator. */
		groupSize?: number;
	} = $props();
</script>

<PinInputPrimitive.Root
	bind:ref
	bind:inputRef
	bind:value
	{maxlength}
	data-slot="pin-input"
	class={cn(
		'group/pin-input flex w-full items-center justify-center gap-1.5 has-disabled:opacity-60 sm:gap-2',
		className
	)}
	{...restProps}
>
	{#snippet children({ cells })}
		{#each cells as cell, index (index)}
			{#if index > 0 && index % groupSize === 0}
				<span aria-hidden="true" class="bg-border h-0.5 w-2 shrink-0 rounded-full"></span>
			{/if}
			<PinInputPrimitive.Cell
				{cell}
				class="bg-foreground/5 border-border text-foreground data-active:border-ring data-active:ring-ring/50 group-has-aria-invalid/pin-input:border-destructive flex aspect-square max-w-12 min-w-0 flex-1 items-center justify-center rounded-lg border font-mono text-xl transition-colors data-active:ring-3 sm:text-2xl"
			>
				{#if cell.char !== null}
					{cell.char}
				{:else if cell.hasFakeCaret}
					<span class="bg-foreground h-6 w-px animate-pulse"></span>
				{/if}
			</PinInputPrimitive.Cell>
		{/each}
	{/snippet}
</PinInputPrimitive.Root>
