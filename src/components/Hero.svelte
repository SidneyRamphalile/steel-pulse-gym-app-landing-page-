<script>
	import CTAs from './CTAs.svelte';
	import Header from './Header.svelte';
	import SectionWrapper from './SectionWrapper.svelte';
	import Stars from './Stars.svelte';
</script>

<SectionWrapper>
	<Header />

	<!-- Hero Section -->
	<div class="flex flex-col items-center gap-10 pb-10 md:flex-1 md:justify-center md:pb-14">
		<h2
			class="mx-auto w-full max-w-[1200px] text-center text-5xl font-semibold sm:text-6xl md:text-7xl lg:text-8xl"
		>
			<span class="text-indigo-400">Gym</span>
			Training <span class="text-slate-600 line-through">Is Hard</span><br />
			Just Got <span class="text-indigo-400">Easier</span>
		</h2>

		<p class="mx-auto w-full max-w-[1000px] text-center text-xl sm:text-2xl md:text-3xl">
			Less thinking & more doing. We're the trainer in your pocket full of <span class="italic">
				personalized workouts, exercise explanations, analytics
			</span> and much more.
		</p>

		<CTAs />
   <Stars/>
	</div>
</SectionWrapper>
