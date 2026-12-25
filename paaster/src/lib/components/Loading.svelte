<script lang="ts">
	import { Spinner } from '#lib/components/ui/spinner/index.js';
</script>

<div class="flex min-h-screen flex-col items-center justify-center gap-6">
	<div class="flex flex-col items-center gap-6">
		<Spinner class="text-primary size-20" />
	</div>
	<div class="text-muted-foreground text-xl font-medium tracking-wide">
		Loading<span class="ml-0.5 animate-bounce" style="animation-delay: 0ms">.</span>
		<span class="animate-bounce" style="animation-delay: 200ms">.</span>
		<span class="animate-bounce" style="animation-delay: 400ms">.</span>
	</div>
</div>
