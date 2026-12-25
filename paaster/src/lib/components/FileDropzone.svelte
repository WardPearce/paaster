<script lang="ts">
	import type { Snippet } from 'svelte';

	let {
		onfile,
		children
	}: { onfile: (file: File) => void; children: Snippet<[{ dragging: boolean }]> } = $props();

	let dragging = $state(false);

	// Dragged text is left alone, so it can still be dropped into inputs as usual.
	function hasFiles(event: DragEvent) {
		return event.dataTransfer?.types.includes('Files') ?? false;
	}

	function onDragOver(event: DragEvent) {
		if (!hasFiles(event)) return;

		// Without this the browser opens the file instead of firing a drop event.
		event.preventDefault();
		dragging = true;
	}

	function onDragLeave(event: DragEvent & { currentTarget: HTMLElement }) {
		// Also fires when moving onto a child element, which isn't leaving the dropzone.
		if (event.currentTarget.contains(event.relatedTarget as Node | null)) return;
		dragging = false;
	}

	function onDrop(event: DragEvent) {
		if (!hasFiles(event)) return;

		event.preventDefault();
		dragging = false;

		const file = event.dataTransfer?.files[0];
		if (file) onfile(file);
	}
</script>

<div
	role="presentation"
	ondragenter={onDragOver}
	ondragover={onDragOver}
	ondragleave={onDragLeave}
	ondrop={onDrop}
>
	{@render children({ dragging })}
</div>
