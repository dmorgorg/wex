<script>
	import Header from '#lib/components/Header.svelte'
	const topMatter = {
		theme: 'home',
		headerLeft: ['WorkedExampl.es', false],
		headerRight: ['A Selection', false], // statics, strength, fluids
	}
</script>

<div class="container {topMatter.theme}">
	<Header {topMatter} />
	<main>
		<ul class="outer alkesItalic">
			<li class="math discipline">
				Mathematics
				<ul>
					<li class="subject">
						Calculus
						<ol>
							<li class="topic">
								Limits and Continuity:
								<ol class="sub-topic">
									<!-- <li>
										<a href="/math/calculus/01limits/defs">Definitions and Theorems.</a><br />
									</li> -->
									<li>
										<a href="/math/calculus/01limits/defs">Definitions and Theorems.</a> Examples:
										<ol class="inline sub-sub-topic">
											<li>
												<a href="/math/calculus/01limits/01basic"
													>Limits&nbsp;of&nbsp;a&nbsp;Function</a
												>
											</li>
											<li>
												<!-- the code is for non-breaking hyphen -->
												<a href="/math/calculus/01limits/02oneSided">One&#8209;sided&nbsp;Limits</a>
											</li>
											<li>
												<a href="/math/calculus/01limits/03infinity"
													>Limits&nbsp;at&nbsp;Infinity&nbsp;and&nbsp;Infinite&nbsp;Limits</a
												>
											</li>
											<li>
												<a href="/math/calculus/01limits/04continuity/"
													>Continuity&nbsp;of&nbsp;a&nbsp;Function</a
												>
											</li>
										</ol>
									</li>
								</ol>
							</li>

							<li class="topic"><strike>Differentiation</strike></li>
							<li class="topic"><strike>Integration</strike></li>
						</ol>
					</li>
				</ul>
			</li>
			<li class="statics discipline">
				<strike>Statics</strike>
				<ul class="no-style">
					<li>
						<ol>
							<li class="topic"><a href="/statics/01math"><strike>Math Review</strike></a></li>
							<li class="topic"><strike>Force Vectors</strike></li>
							<li class="topic"><strike>Equilibrium of a Particle</strike></li>
							<li class="topic"><strike>Centroids</strike></li>
							<li class="topic"><strike>Moments</strike></li>
							<li class="topic"><strike>Equilibrium of Rigid Bodies</strike></li>
							<li class="topic"><strike>Method of Joints</strike></li>
							<li class="topic"><strike>Method of Sections</strike></li>
							<li class="topic"><a href="/statics/09CF"><strike>Complex Frames</strike></a></li>
						</ol>
					</li>
				</ul>
			</li>
			<li class="fluids discipline">
				<strike>Fluids</strike>
				<ul class="no-style">
					<li>
						<ol>
							<li class="topic"><strike>The Nature of Fluids and Pressure Measurement</strike></li>
							<li class="topic" value="3">
								<strike>The Flow of Fluids and Bernoulli's Equation</strike>
							</li>
							<li class="topic" value="12"><strike>Open Channel Flow</strike></li>
						</ol>
					</li>
				</ul>
			</li>
		</ul>
	</main>
</div>

<style lang="scss">
	main {
		ul.outer {
			// border: 1px solid blue;
			font-size: 125%;
			list-style-type: none;
			margin-inline: auto;
			margin-top: 0;
			padding: 0;
		}
		.no-style {
			list-style-type: none;
		}
		// calculus
		li.subject {
			font-size: 0.9em;
			list-style-type: none;
			padding-left: 0;
			margin-left: 0;
		}
		li.topic {
			counter-reset: topic-list; /*limits, differentiation, int.. */
			font-size: 0.8em;
			// margin-left: 1rem;
		}
		ol.sub-topic {
			margin-left: 0;
			padding-left: 0;

			li {
				color: grey;
				display: inline;
			}
		}
	}
	ol.sub-sub-topic {
		// border: 1px solid green;
		counter-increment: topic-list;
		counter-reset: sub-sub-topic-list;
		margin-left: 0;
		padding-left: 0;
		li {
			&:not(:last-child)::after {
				content: '\00A0\00A0\00A0\00A0';
			}
		}
		li a {
			counter-increment: sub-sub-topic-list;
			&::before {
				content: counter(topic-list) '.' counter(sub-sub-topic-list) '.\00A0';
			}
		}
	}
	.no-number {
		list-style-type: none;
	}
	.inline {
		display: inline;
	}
	a {
		color: inherit;
		text-decoration: none;
		&:hover {
			text-decoration: underline;
			color: black;
			font-weight: 500;
		}
	}
	.discipline {
		margin-bottom: 2rem;
	}
</style>
