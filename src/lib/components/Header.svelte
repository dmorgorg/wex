<script>
	let { topMatter } = $props()
	let tm = $derived(topMatter)
</script>

<header class={topMatter.theme}>
	<div class="left">
		<!-- if is linked -->
		{#if tm.headerLeft[1]}
			<h3>
				<a href={tm.headerLeft[2]}>{@html tm.headerLeft[0]}</a>
			</h3>
			<!-- if not linked -->
		{:else}
			<h3>{tm.headerLeft[0]}</h3>
		{/if}
	</div>

	<div class="right">
		<!-- if is linked -->
		{#if tm.headerRight[1]}
			<h3>
				<a href={tm.headerRight[2]}>{@html tm.headerRight[0]}</a>
			</h3>
		{:else}
			<!-- if not linked -->
			<h3>{@html tm.headerRight[0]}</h3>
		{/if}
	</div>
</header>

<style>
	header h3 {
		font-size: 1.25em;
		/* margin-block: 0; */
		margin-top: 0.125em;
	}
</style>
