<script lang="ts">
	import { onMount } from 'svelte';
	import AOS from 'aos';
	import 'aos/dist/aos.css';
	import type { Content } from '@prismicio/client';
	import { PrismicRichText } from '@prismicio/svelte';

	export let slice: Content.TwoColumnTextImageLinksSlice;

	onMount(() => {
		AOS.init({
			duration: 600,
			easing: 'ease-in-out',
			once: false,
			mirror: false,
			offset: 10
		});
	});
</script>

<section data-slice-type={slice.slice_type} data-slice-variation={slice.variation} class="py-12">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="flex flex-col md:flex-row md:space-x-8 items-center">
			<!-- Text Column -->
			<div
				class="w-full md:w-1/2 mb-8 md:mb-0 {!slice.primary.text_left_image_right
					? 'md:order-2 md:mr-6'
					: 'md:order-1 md:ml-6'}"
				data-aos="fade-up"
				data-aos-delay="100"
			>
				<h2 class="text-gray-700 tracking-widest text-lg md:text-3xl mb-6">
					{slice.primary.title}
				</h2>
				<div class="prose max-w-none rich-text-content">
					<PrismicRichText field={slice.primary.text} />
				</div>
			</div>

			<!-- Image Column -->
			<div
				class="w-full md:w-1/2 {!slice.primary.text_left_image_right ? 'md:order-1' : 'md:order-2'}"
				data-aos={slice.primary.text_left_image_right ? 'fade-left' : 'fade-right'}
				data-aos-delay="200"
			>
				{#if slice.primary.image?.url}
					<img
						src={slice.primary.image.url}
						alt={slice.primary.image.alt || ''}
						class="w-full h-auto"
					/>
				{:else}
					<div class="bg-gray-200 rounded-lg w-full h-80 flex items-center justify-center">
						<p class="text-gray-500">Image placeholder</p>
					</div>
				{/if}
			</div>
		</div>
	</div>
</section>

<style>
	.rich-text-content :global(p) {
		margin-bottom: 1.5rem;
	}

	.rich-text-content :global(p:last-child) {
		margin-bottom: 0;
	}

	.rich-text-content :global(ul) {
		list-style-type: disc;
		list-style-position: inside;
		color: slategray;
		font-weight: bold;
		font-size: 14px;
	}

	/* Inline text links: green text, no background highlight */
	.rich-text-content :global(a) {
		color: #6da63f;
		font-weight: 600;
		text-decoration: underline;
		text-decoration-thickness: 1px;
		text-underline-offset: 3px;
		background: none;
		padding: 0;
		transition: color 0.2s;
	}

	.rich-text-content :global(a:hover) {
		color: #5a9740;
		text-decoration-thickness: 2px;
	}
</style>
