<script>
	import Header from '#lib/components/Header.svelte'
	import WE from '#lib/components/WE.svelte'
	import { ki, kd } from '#lib/utilities.js'
	const levels = 1
	const topMatter = {
		theme: 'statics',
		headerLeft: ['WorkedExampl.es', true, '/'],
		headerRight: ['Statics', false],
	}
</script>

<div class="container {topMatter.theme}">
	<Header {topMatter} />
	<main>
		<h4>1. Math Review</h4>

		<!-- !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -->

		<WE {levels}>
			Solve {@html ki` \delta = \large\frac{F\cdot L}{A\cdot E}`} for {@html ki`E`}

			{#snippet solution()}
				Multiply both sides of the equation by {@html ki`E/\delta`}.
				{@html kd`
				 	\begin{aligned}
				 		\cancel{\delta}\cdot\frac{E}{\cancel{\delta}}  &= \frac{F\cdot L}{A\cdot \cancel{E}}\cdot\frac{\cancel{E}}{\delta} \\[10pt]
            E &= \frac{F\cdot L}{A\cdot \delta}						
					\end{aligned}
				`}
			{/snippet}

			{#snippet answer()}
				{@html ki`E = \Large\frac{F\cdot L}{A\cdot \delta}	`}
			{/snippet}
		</WE>

		<!-- !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -->

		<WE {levels}>
			Solve {@html ki` a^2 = b^2+c^2`} for {@html ki`b`}

			{#snippet solution()}
				{@html kd`
				 	\begin{aligned}
				 		a^2 &= b^2+c^2	\\			
				 		\Rightarrow b^2 &= c^2-a^2			
				 		\Rightarrow b &= \pm\sqrt{c^2-a^2}				
					\end{aligned}
				`}
			{/snippet}

			{#snippet answer()}
				{@html ki`b = \pm\sqrt{c^2-a^2}`}
			{/snippet}
		</WE>

		<!-- !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -->

		<WE {levels}>
			Solve {@html ki` V=\frac 43\pi r^3`} for {@html ki`r`}

			{#snippet solution()}
				{@html kd`
				 	\begin{aligned}
				 		V &=\frac 43\pi r^3	\\[5pt]			
				 		\Rightarrow r^3 &= \frac{3V}{4\pi} \\[5pt]				
				 		\Rightarrow r &= \sqrt[3]{\frac{3V}{4\pi}}				
					\end{aligned}
				`}
			{/snippet}

			{#snippet answer()}
				{@html ki`r = \sqrt[3]{\frac{3V}{4\pi}}`}
			{/snippet}
		</WE>

		<!-- !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -->

		<WE {levels}>
			Solve {@html ki`c^2=a^2+b^2-2bc\cos C`} for {@html ki`\cos C`}

			{#snippet solution()}
				{@html kd`
				 	\begin{aligned}
				 		c^2 &=a^2+b^2-2bc\cos C	\\[5pt]			
				 		\Rightarrow \cos C &= \frac{a^2+b^2-c^2}{2ab} 		
					\end{aligned}
				`}
			{/snippet}

			{#snippet answer()}
				{@html ki`\cos C = \Large\frac{a^2+b^2-c^2}{2ab}`}
			{/snippet}
		</WE>

		<!-- !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -->

		<WE {levels}>
			Solve {@html ki`b^2=a^2+c^2-2ac\cos{}B`} for {@html ki`B`}

			{#snippet solution()}
				{@html kd`
				 	\begin{aligned}
				 		b^2 &= a^2+c^2-2ac\cos B	\\[5pt]			
				 		\Rightarrow \cos B &= \frac{a^2+c^2-b^2}{2ac} \\[5pt]			
				 		\Rightarrow  B &= \cos^{-1} \left[\frac{a^2+c^2-b^2}{2ac}	\right]
					\end{aligned}
				`}
			{/snippet}

			{#snippet answer()}
				{@html ki`B = \cos^{-1} \large\left[\frac{a^2+c^2-b^2}{2ac}	\right]`}
			{/snippet}
		</WE>

		<!-- !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -->

		<WE {levels}>
			One representation of the Hazen-Williams Equation for flow of water in a pipe is:
			{@html kd`Q=\frac{CD^{2.63}\left(\frac{h_L}{L}\right)^{0.54}}{279000}`}
			Solve the equation for {@html ki`h_L`}, then evaluate {@html ki`h_L`} using the values {@html ki`Q=135`},
			{@html ki`C=120`}, {@html ki`D=202.7`} and {@html ki`L=1200`}.

			{#snippet solution()}
				{@html kd`
				 	\begin{aligned}
				 		Q &= \frac{CD^{2.63}\left(\frac{h_L}{L}\right)^{0.54}}{279000}	\\[10pt]			
				 		\Rightarrow \left(\frac{h_L}{L}\right)^{0.54} &= \frac{279000Q}{CD^{2.63}} \\[10pt]			
				 		\Rightarrow  \frac{h_L}{L} &= \left[\frac{279000Q}{CD^{2.63}}\right]^{1/0.54} \\[10pt]
				 		\Rightarrow  h_L &= L\left[\frac{279000Q}{CD^{2.63}}\right]^{1.852} \\[10pt]
					\end{aligned}
				`}
				Now, find {@html ki`h_L`} for the given values:
				{@html kd`
				 	\begin{aligned}				 		
				 		h_L &= L\left[\frac{279000Q}{CD^{2.63}}\right]^{1.852} \\[10pt]
				 		 &= 1200\left[\frac{279000\cdot 135}{120(202.7)^{2.63}}\right]^{1.852} \\[10pt]
             &= 105.4
					\end{aligned}
				`}
			{/snippet}

			{#snippet answer()}
				{@html ki`h_L = L\Large\left[\frac{279000Q}{CD^{2.63}}\right]^{1.852}\normalsize = 105.4`}
			{/snippet}
		</WE>
	</main>
</div>

<style>
	main {
		font-size: 18pt;
		counter-reset: section-counter 1 subsection-counter 0 subsubsection-counter 0 problem-counter 0;
	}
</style>
