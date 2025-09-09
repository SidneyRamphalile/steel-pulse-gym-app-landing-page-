<script>
	export let id;
	export let fullScreen = false; // 👈 optional prop
</script>

<section {id} class={`flex flex-col px-4 ${fullScreen ? 'min-h-screen' : ''}`}>
	<div class="mx-auto flex w-full max-w-[1400px] flex-1 flex-col">
		<slot />
	</div>
</section>
