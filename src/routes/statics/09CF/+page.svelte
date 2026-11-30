<script>
	import Header from '#lib/components/Header.svelte'
	import WE from '#lib/components/WE.svelte'
	import { ki, kd } from '#lib/utilities.js'
	const levels = 2
	const topMatter = {
		theme: 'statics',
		headerLeft: ['WorkedExampl.es', true, '/'],
		headerRight: ['Statics', false],
	}
</script>

<div class="container {topMatter.theme}">
	<Header {topMatter} />
	<main>
		<h4>9. Complex Frames</h4>
	</main>
</div>

<style>
	h4 {
		margin-top: 0;
	}
</style>
