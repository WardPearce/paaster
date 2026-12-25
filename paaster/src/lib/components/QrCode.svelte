<script lang="ts">
	import { qr } from '@svelte-put/qr/img';
	import { themeStore } from '#lib/client/stores';
	import { oklchToHex } from '#lib/client/colors';

	let {
		data,
		width = 280,
		height = 280
	}: { data: string; width?: number; height?: number } = $props();

	let moduleFill = $state<string>();
	let backgroundFill = $state<string>();

	$effect(() => {
		if (typeof document !== 'undefined') {
			$themeStore;
			const primary = getComputedStyle(document.documentElement)
				.getPropertyValue('--primary')
				.trim();
			const background = getComputedStyle(document.documentElement)
				.getPropertyValue('--background')
				.trim();
			moduleFill = oklchToHex(primary);
			backgroundFill = oklchToHex(background);
		}
	});
</script>

<img
	use:qr={{
		data,
		moduleFill,
		anchorOuterFill: moduleFill,
		anchorInnerFill: moduleFill,
		backgroundFill,
		width,
		height
	}}
	alt="QR Code"
	{width}
	{height}
/>
