<script>
	import ProductCard from './ProductCard.svelte';
	import SectionWrapper from './SectionWrapper.svelte';
	let productFeatures = [
		{
			featureList: [
				'Daily streak counter',
				'Weights and reps tracker',
				'Community challenges',
				'Every workout is new and exciting'
			],
			description:
				'Steel Pulse ensures all users have the information they need to train safely and train effectively.',
			imgUrl: 'assets/selection.png'
		},
		{
			featureList: [
				'Select your preferences',
				'Personalize your workouts',
				'Customize your training',
				'Guarentees progress on all core exercises'
			],
			description:
				'Build your streaks and see your progress with our amazing tracking and analytics features',
			imgUrl: 'assets/training.png'
		},
		{
			featureList: [
				'Eliminating guesswork',
				'Save time',
				'Achieve the performance you seek',
				'Builds functional strength'
			],
			description:
				'Enter as much information about yourself as you desire to ensure all workouts are personalixed to your every need.',
			imgUrl: 'assets/goal.png'
		}
	];
</script>

<SectionWrapper id="product">
	<div class="flex flex-col items-center justify-center gap-10 pb-10 sm:gap-14 md:gap-24 md:pb-14">
		<div class="flex flex-col gap-2">
			<p class="text-center text-base opacity-60 sm:text-lg md:text-xl">
				Start your lifetime <span class="text-indigo-400">gym streak</span>
				today
			</p>
			<h3
				class="mx-auto w-full max-w-[1000px] text-center text-4xl font-semibold sm:text-xl md:text-6xl"
			>
				Features For Everyone
			</h3>
		</div>

		{#each productFeatures as productFeature, index}
			<ProductCard {productFeature} {index}>
				{#if index === 0}
					Experience a beginner exercise <span class="font-medium text-indigo-400"> master</span> class
				{:else if index === 1}
					Lay the foundations for <span class="font-medium text-indigo-400">routine</span> and consistency
				{:else}
					Workouts specific to your <span class="font-medium text-indigo-400">environment</span> and
					<span class="font-medium text-indigo-400">expertise</span>
				{/if}
			</ProductCard>
		{/each}
	</div>
</SectionWrapper>
