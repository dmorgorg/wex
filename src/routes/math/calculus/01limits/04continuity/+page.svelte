<script>
	import Header from '#lib/components/Header.svelte'
	import WE from '#lib/components/WE.svelte'
	import { ki, kd } from '#lib/utilities.js'
	const levels = 2
	const topMatter = {
		theme: 'math',
		headerLeft: ['WorkedExampl.es', true, '/'],
		headerRight: ['1. Limits and Continuity', false], // statics, strength, fluids
	}
</script>

<div class="container {topMatter.theme}">
	<Header {topMatter} />
	<main>
		<div>
			<a href="/math/calculus/01limits/defs" class="defs"
				>Limits and Continuity: Definitions and Theorems</a
			>
		</div>
		<h4>1.4 Continuity of a Function</h4>

		<!-- !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -->

		<WE {levels}>
			Evaluate {@html ki`\displaystyle \lim_{x \to 2} (3x^2 - 5x + 2)`}

			{#snippet solution()}
				<blockquote>
					Since {@html ki`3x^2 - 5x + 2`} is defined for all {@html ki`x`}, we can simply evaluate
					the expression at {@html ki`x=2`}
				</blockquote>
				{@html kd`\displaystyle \lim_{x \to 2} (3x^2 - 5x + 2)=3(2)^2 -5(2)+2 = 4`}
			{/snippet}

			{#snippet answer()}
				{@html kd`\displaystyle \lim_{x \to 2} (3x^2 - 5x + 2)=4`}
			{/snippet}
		</WE>
	</main>
</div>

<style>
	main {
		counter-reset: section-counter 1 subsection-counter 4 subsubsection-counter 0 problem-counter 0;
	}
</style>
