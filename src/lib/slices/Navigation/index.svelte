<script lang="ts">
	import type { Content } from '@prismicio/client';
	import { PrismicLink } from '@prismicio/svelte';
	import { fade, scale, slide } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import { onMount } from 'svelte';

	export let slice: Content.NavigationSlice;

	type ServiceLink = { label: string; href: string; indent?: boolean; children?: ServiceLink[] };
	type ServiceCategory = { title: string; items: ServiceLink[] };

	const serviceMenu: ServiceCategory[] = [
		{
			title: 'Managed Services',
			items: [
				{ label: 'Managed IT', href: '/managed-it' },
				{ label: 'Co-Managed IT', href: '/co-managed-it-services' },
				{ label: 'Cloud Services', href: '/cloud-services' },
				{ label: 'Backup & Disaster Recovery', href: '/backup-and-disaster-recovery' },
				{ label: 'IaaS', href: '/iaas-hosting-services' },
				{ label: 'Hardware as a Service', href: '/hardware-as-a-service' }
			]
		},
		{
			title: 'Cybersecurity',
			items: [
				{ label: 'Managed Cybersecurity', href: '/managed-cybersecurity-los-angeles' },
				{ label: 'Identity and access management (IAM)', href: '/identity-access-management-services' },
				{
					label: 'SOC',
					href: '/soc-as-a-service',
					children: [
						{ label: 'MDR', href: '/managed-detection-response-mdr' },
						{ label: 'SIEM', href: '/siem-services' }
					]
				},
				{ label: 'Cyberfit Assessment', href: '/cybersecurity-assessment-services' },
				{ label: 'Security Awareness Training', href: '/security-awareness-training' },
				{ label: 'Pen Testing', href: '/penetration-testing-services-california' }
			]
		},
		{
			title: 'Professional Services',
			items: [
				{ label: 'Compliance Solutions', href: '/compliance' },
				{ label: 'Virtual CISO (vCISO)', href: '/virtual-ciso-services-for-california-businesses' },
				{ label: 'vCIO Services', href: '/vcio-services-for-los-angeles-and-california-businesses' },
				{ label: 'Digital Transformation', href: '/digital-transformation-services' },
				{ label: 'Training and funding sources', href: '/tfs/' },
				{ label: 'Data Analytics', href: '/data-analytics-services' }
			]
		}
	];

	// State to control dropdown visibility
	let activeMenu: string | null = null;
	// State to control mobile menu visibility
	let isMobileMenuOpen = false;

	// Toggle function for any dropdown menu
	function toggleMenu(menuName: string, event: MouseEvent) {
		// Prevent the click from bubbling up to the window
		if (event) event.stopPropagation();

		if (activeMenu === menuName) {
			// If this menu is already open, close it
			activeMenu = null;
		} else {
			// Otherwise, close any open menu and open this one
			activeMenu = menuName;
		}
	}

	// Function to handle link clicks
	function handleLinkClick() {
		activeMenu = null;
		isMobileMenuOpen = false;
	}

	// Toggle mobile menu
	function toggleMobileMenu() {
		isMobileMenuOpen = !isMobileMenuOpen;
	}

	// Close the menu when clicking outside of any menu component
	function handleClickOutside(event: MouseEvent) {
		// Only process if a menu is active
		if (!activeMenu) return;

		const target = event.target as HTMLElement;
		// Check if the click was on a menu button
		const wasClickOnMenuButton = target.closest('[data-menu-button]');

		// Check if the click was inside a dropdown
		const wasClickInDropdown = target.closest('[data-dropdown]');

		// If click was neither on a menu button nor inside a dropdown, close the menu
		if (!wasClickOnMenuButton && !wasClickInDropdown) {
			activeMenu = null;
		}
	}
</script>

<svelte:window on:click={handleClickOutside} />

<nav
	class="fixed top-0 left-0 right-0 z-[9999] bg-white shadow font-text font-light uppercase font-xs tracking-wider w-full"
>
	<div class="max-w-7xl mx-auto px-2 sm:px-0 w-full">
		<!-- Top bar with phone button -->
		<div class="flex justify-end py-2 w-full">
			<a
				href="/contact"
				class="inline-flex items-center justify-center gap-x-1.5 bg-orange-500 hover:bg-orange-600 text-white px-3 py-2 min-w-[180px] font-text font-light uppercase text-xs mr-3 whitespace-nowrap overflow-hidden"
			>
				Speak to an IT Expert
			</a>
		</div>

		<div class="flex justify-between h-10">
			<!-- Logo -->
			<div class="flex-shrink-0 flex items-center">
				<a href="/"
					><img
						src="/images/logo.svg"
						alt="Logo"
						width="288"
						height="24"
						class="h-5 sm:h-4 lg:h-6 my-3 ml-3"
					/></a
				>
			</div>

			<!-- Desktop Navigation -->
			<div class="hidden md:flex items-center">
				<ul class="flex items-center space-x-6 font-text font-medium text-sm md:mr-3">
					<li class="hover:text-black flex items-center">
						<a href="/" on:click={handleLinkClick}>HOME</a>
					</li>

					<!-- About Menu -->
					<li class="relative inline-block text-left flex items-center">
						<div>
							<button
								type="button"
								class="inline-flex w-full justify-center gap-x-1.5 bg-white font-text font-medium"
								id="about-menu-button"
								data-menu-button="about"
								aria-expanded={activeMenu === 'about'}
								aria-haspopup="true"
								on:click={(e) => toggleMenu('about', e)}
							>
								ABOUT
								<svg
									class="-mr-1 size-5 text-gray-400"
									viewBox="0 0 20 20"
									fill="currentColor"
									aria-hidden="true"
									data-slot="icon"
								>
									<path
										fill-rule="evenodd"
										d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
										clip-rule="evenodd"
									/>
								</svg>
							</button>
						</div>

						{#if activeMenu === 'about'}
							<div
								data-dropdown="about"
								class="absolute right-0 z-10 mt-2 w-56 origin-top-right rounded-md bg-white shadow-lg ring-1 ring-black/5 focus:outline-none"
								role="menu"
								aria-orientation="vertical"
								aria-labelledby="about-menu-button"
								tabindex="-1"
								in:scale={{ duration: 100, start: 0.95, opacity: 0, easing: cubicOut }}
								out:scale={{ duration: 75, start: 1, opacity: 1, easing: cubicOut }}
							>
								<div class="py-1" role="none">
									<a
										href="/about-us-history"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>History</a
									>
									<a
										href="/about-us-our-commitment"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>Our Commitment</a
									>
									<a
										href="/advisory-board"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>Advisory Board</a
									>
									<a
										href="/faqs"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>FAQs</a
									>
									<a
										href="/news"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>Press</a
									>
								</div>
							</div>
						{/if}
					</li>

					<!-- Services Menu -->
					<li class="relative inline-block text-left flex items-center">
						<div>
							<button
								type="button"
								class="inline-flex w-full justify-center gap-x-1.5 bg-white font-text font-medium"
								id="services-menu-button"
								data-menu-button="services"
								aria-expanded={activeMenu === 'services'}
								aria-haspopup="true"
								on:click={(e) => toggleMenu('services', e)}
							>
								SERVICES
								<svg
									class="-mr-1 size-5 text-gray-400"
									viewBox="0 0 20 20"
									fill="currentColor"
									aria-hidden="true"
									data-slot="icon"
								>
									<path
										fill-rule="evenodd"
										d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
										clip-rule="evenodd"
									/>
								</svg>
							</button>
						</div>

						{#if activeMenu === 'services'}
							<div
								data-dropdown="services"
								class="fixed left-1/2 top-[96px] z-10 w-[min(1200px,96vw)] -translate-x-1/2 origin-top rounded-md bg-white shadow-lg ring-1 ring-black/5 focus:outline-none"
								role="menu"
								aria-orientation="vertical"
								aria-labelledby="services-menu-button"
								tabindex="-1"
								in:scale={{ duration: 100, start: 0.95, opacity: 0, easing: cubicOut }}
								out:scale={{ duration: 75, start: 1, opacity: 1, easing: cubicOut }}
							>
								<div class="px-12 py-10" role="none">
									<!-- Grid layout for services -->
									<div class="grid grid-cols-1 md:grid-cols-3 gap-x-14">
										{#each serviceMenu as category, i}
											<div class={i > 0 ? 'md:border-l md:border-gray-200 md:pl-14' : ''}>
												<h3 class="font-medium text-green-700 uppercase tracking-wider mb-4">
													{category.title}
												</h3>
												<ul>
													{#each category.items as item}
														{#if item.children}
															<li class="group/sub">
																<a
																	href={item.href}
																	class="flex items-center justify-between py-3 text-sm text-gray-700 hover:text-gray-900 border-b border-gray-100"
																	on:click={handleLinkClick}
																>
																	{item.label}
																	<svg
																		class="w-4 h-4 text-gray-400 transition-transform duration-200 group-hover/sub:rotate-180"
																		viewBox="0 0 20 20"
																		fill="currentColor"
																		aria-hidden="true"
																	>
																		<path
																			fill-rule="evenodd"
																			d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
																			clip-rule="evenodd"
																		/>
																	</svg>
																</a>
																<ul
																	class="max-h-0 overflow-hidden transition-all duration-200 group-hover/sub:max-h-40"
																>
																	{#each item.children as child}
																		<li>
																			<a
																				href={child.href}
																				class="block py-3 pl-6 text-sm text-gray-700 hover:text-gray-900 border-b border-gray-100"
																				on:click={handleLinkClick}
																			>
																				{child.label}
																			</a>
																		</li>
																	{/each}
																</ul>
															</li>
														{:else}
															<li>
																<a
																	href={item.href}
																	class="block py-3 text-sm text-gray-700 hover:text-gray-900 border-b border-gray-100 {item.indent
																		? 'pl-6'
																		: ''}"
																	on:click={handleLinkClick}
																>
																	{item.label}
																</a>
															</li>
														{/if}
													{/each}
												</ul>
											</div>
										{/each}
									</div>
								</div>
							</div>
						{/if}
					</li>

					<!-- Industries Menu -->
					<li class="relative inline-block text-left flex items-center">
						<div>
							<button
								type="button"
								class="inline-flex w-full justify-center gap-x-1.5 bg-white font-text font-medium"
								id="industries-menu-button"
								data-menu-button="industries"
								aria-expanded={activeMenu === 'industries'}
								aria-haspopup="true"
								on:click={(e) => toggleMenu('industries', e)}
							>
								INDUSTRIES
								<svg
									class="-mr-1 size-5 text-gray-400"
									viewBox="0 0 20 20"
									fill="currentColor"
									aria-hidden="true"
									data-slot="icon"
								>
									<path
										fill-rule="evenodd"
										d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
										clip-rule="evenodd"
									/>
								</svg>
							</button>
						</div>

						{#if activeMenu === 'industries'}
							<div
								data-dropdown="industries"
								class="absolute right-0 z-10 mt-2 w-56 origin-top-right rounded-md bg-white shadow-lg ring-1 ring-black/5 focus:outline-none"
								role="menu"
								aria-orientation="vertical"
								aria-labelledby="industries-menu-button"
								tabindex="-1"
								in:scale={{ duration: 100, start: 0.95, opacity: 0, easing: cubicOut }}
								out:scale={{ duration: 75, start: 1, opacity: 1, easing: cubicOut }}
							>
								<div class="py-1" role="none">
									<!-- Manufacturing with submenu -->
									<div class="relative group/submenu">
										<a
											href="/manufacturing"
											class="flex items-center justify-between px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
											role="menuitem"
											tabindex="-1"
											on:click={handleLinkClick}
										>
											Manufacturing
											<svg
												class="w-4 h-4 ml-2"
												fill="none"
												stroke="currentColor"
												viewBox="0 0 24 24"
											>
												<path
													stroke-linecap="round"
													stroke-linejoin="round"
													stroke-width="2"
													d="M9 5l7 7-7 7"
												/>
											</svg>
										</a>
										<!-- Submenu -->
										<div
											class="absolute left-full top-0 ml-0 w-48 origin-top-left rounded-md bg-white shadow-lg ring-1 ring-black/5 focus:outline-none invisible opacity-0 group-hover/submenu:visible group-hover/submenu:opacity-100 transition-all duration-150"
										>
											<div class="py-1">
												<a
													href="/food-manufacturing"
													class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
													role="menuitem"
													tabindex="-1"
													on:click={handleLinkClick}
												>
													Food Manufacturing
												</a>
												<a
													href="/aerospace-manufacturing"
													class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
													role="menuitem"
													tabindex="-1"
													on:click={handleLinkClick}
												>
													Aerospace Manufacturing
												</a>

												<a
													href="/medical-device-manufacturers"
													class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
													role="menuitem"
													tabindex="-1"
													on:click={handleLinkClick}
												>
													Medical Device Manufacturing
												</a>

												<a
													href="/consumer-product-manufacturing"
													class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
													role="menuitem"
													tabindex="-1"
													on:click={handleLinkClick}
												>
													Consumer Product Manufacturing
												</a>
											</div>
										</div>
									</div>

									<a
										href="/professional-services-firms"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}
									>
										Professional Services
									</a>
									<a
										href="/engineering-and-architecture"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}
									>
										Engineering and Architecture
									</a>
									<a
										href="/distribution"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}
									>
										Distribution
									</a>
									<a
										href="/real-estate"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}
									>
										Real Estate
									</a>
								</div>
							</div>
						{/if}
					</li>

					<!-- Resources Menu -->
					<li class="relative inline-block text-left flex items-center">
						<div>
							<button
								type="button"
								class="inline-flex w-full justify-center gap-x-1.5 bg-white font-text font-medium"
								id="resources-menu-button"
								data-menu-button="resources"
								aria-expanded={activeMenu === 'resources'}
								aria-haspopup="true"
								on:click={(e) => toggleMenu('resources', e)}
							>
								RESOURCES
								<svg
									class="-mr-1 size-5 text-gray-400"
									viewBox="0 0 20 20"
									fill="currentColor"
									aria-hidden="true"
									data-slot="icon"
								>
									<path
										fill-rule="evenodd"
										d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
										clip-rule="evenodd"
									/>
								</svg>
							</button>
						</div>

						{#if activeMenu === 'resources'}
							<div
								data-dropdown="resources"
								class="absolute right-0 z-10 mt-2 w-56 origin-top-right rounded-md bg-white shadow-lg ring-1 ring-black/5 focus:outline-none"
								role="menu"
								aria-orientation="vertical"
								aria-labelledby="resources-menu-button"
								tabindex="-1"
								in:scale={{ duration: 100, start: 0.95, opacity: 0, easing: cubicOut }}
								out:scale={{ duration: 75, start: 1, opacity: 1, easing: cubicOut }}
							>
								<div class="py-1" role="none">
									<a
										href="/news"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>News</a
									>
									<a
										href="/case-studies"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>Case Studies</a
									>
									<a
										href="/cybersecurity-risk-assessment"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>Cybersecurity Risk Assessment</a
									>
									<a
										href="/get-your-free-it-budget-tool"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>Free IT Budget Tool</a
									>
								</div>
							</div>
						{/if}
					</li>

					<!-- <li class="hover:text-gray-900 flex items-center">
						<a href="/news" on:click={handleLinkClick}>News</a>
					</li> -->

					<!-- <li class="hover:text-gray-900">
						<a href="/subscribe">Subscribe</a>
					</li> -->

					<!-- Customers Menu -->
					<li class="relative inline-block text-left flex items-center">
						<div class="flex items-center gap-2">
							<button
								type="button"
								class="inline-flex min-w-[180px] justify-center items-center gap-x-1.5 bg-[#800180] hover:bg-purple-900 text-white px-3 font-text font-light uppercase text-xs py-1"
								id="customers-menu-button"
								data-menu-button="customers"
								aria-expanded={activeMenu === 'customers'}
								aria-haspopup="true"
								on:click={(e) => toggleMenu('customers', e)}
							>
								Customers
								<svg
									class="-mr-1 size-5 text-gray-400"
									viewBox="0 0 20 20"
									fill="#fff"
									aria-hidden="true"
									data-slot="icon"
								>
									<path
										fill-rule="evenodd"
										d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
										clip-rule="evenodd"
									/>
								</svg>
							</button>
						</div>

						{#if activeMenu === 'customers'}
							<div
								data-dropdown="customers"
								class="absolute right-0 z-10 mt-2 w-56 origin-top-right rounded-md bg-white shadow-lg ring-1 ring-black/5 focus:outline-none"
								role="menu"
								aria-orientation="vertical"
								aria-labelledby="customers-menu-button"
								tabindex="-1"
								in:scale={{ duration: 100, start: 0.95, opacity: 0, easing: cubicOut }}
								out:scale={{ duration: 75, start: 1, opacity: 1, easing: cubicOut }}
							>
								<div class="py-1" role="none">
									<a
										href="https://get.teamviewer.com/consilien_qs"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>Remote Connect</a
									>
									<a
										href="https://psa.consilien.com/support"
										class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100 hover:text-gray-900"
										role="menuitem"
										tabindex="-1"
										on:click={handleLinkClick}>Login</a
									>
								</div>
							</div>
						{/if}
					</li>
				</ul>
			</div>

			<!-- Mobile menu button -->
			<div class="md:hidden flex items-center">
				<button
					type="button"
					class="inline-flex items-center justify-center p-2 rounded-md text-gray-400 hover:text-gray-500 hover:bg-gray-100"
					aria-expanded={isMobileMenuOpen}
					aria-label="Main menu"
					on:click={toggleMobileMenu}
				>
					<!-- Icon when menu is closed -->
					{#if !isMobileMenuOpen}
						<svg
							class="block h-6 w-6"
							xmlns="http://www.w3.org/2000/svg"
							fill="none"
							viewBox="0 0 24 24"
							stroke="currentColor"
							aria-hidden="true"
						>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M4 6h16M4 12h16M4 18h16"
							/>
						</svg>
					{:else}
						<!-- Icon when menu is open -->
						<svg
							class="block h-6 w-6"
							xmlns="http://www.w3.org/2000/svg"
							fill="none"
							viewBox="0 0 24 24"
							stroke="currentColor"
							aria-hidden="true"
						>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M6 18L18 6M6 6l12 12"
							/>
						</svg>
					{/if}
				</button>
			</div>
		</div>
	</div>

	<!-- Mobile menu -->
	{#if isMobileMenuOpen}
		<div class="md:hidden" transition:slide={{ duration: 300 }}>
			<div class="pt-2 pb-4 space-y-1 bg-white font-text font-medium">
				<a
					href="/"
					class="block py-2 px-3 border-l-4 border-transparent hover:bg-gray-50"
					on:click={handleLinkClick}
				>
					Home
				</a>

				<!-- Mobile About dropdown -->
				<div class="relative">
					<button
						type="button"
						class="flex justify-between w-full py-2 px-3 border-l-4 border-transparent hover:bg-gray-50"
						on:click={(e) => toggleMenu('mobile-about', e)}
					>
						<span class="font-text font-medium">About</span>
						<svg
							class="{activeMenu === 'mobile-about'
								? 'rotate-180'
								: ''} w-5 h-5 transition-transform duration-200"
							viewBox="0 0 20 20"
							fill="currentColor"
						>
							<path
								fill-rule="evenodd"
								d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
								clip-rule="evenodd"
							/>
						</svg>
					</button>

					{#if activeMenu === 'mobile-about'}
						<div class="bg-gray-50 pl-6" transition:slide={{ duration: 200 }}>
							<a
								href="/about-us-history"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								History
							</a>
							<a
								href="/about-us-our-commitment"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Our Commitment
							</a>
							<a
								href="/advisory-board"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Advisory Board
							</a>
							<a
								href="/faqs"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								FAQs
							</a>
							<a
								href="/news"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Press
							</a>
						</div>
					{/if}
				</div>

				<!-- Mobile Services dropdown -->
				<div class="relative">
					<button
						type="button"
						class="flex justify-between w-full py-2 px-3 border-l-4 border-transparent hover:bg-gray-50"
						on:click={(e) => toggleMenu('mobile-services', e)}
					>
						<span class="font-text font-medium">Services</span>
						<svg
							class="{activeMenu === 'mobile-services'
								? 'rotate-180'
								: ''} w-5 h-5 transition-transform duration-200"
							viewBox="0 0 20 20"
							fill="currentColor"
						>
							<path
								fill-rule="evenodd"
								d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
								clip-rule="evenodd"
							/>
						</svg>
					</button>

					{#if activeMenu === 'mobile-services'}
						<div class="bg-gray-50 pl-6" transition:slide={{ duration: 200 }}>
							{#each serviceMenu as category}
								<div class="py-2">
									<div class="px-3 text-gray-800">{category.title}</div>
									{#each category.items as item}
										<a
											href={item.href}
											class="block py-1 pr-3 text-sm text-gray-600 {item.indent ? 'pl-8' : 'pl-3'}"
											on:click={handleLinkClick}
										>
											{item.label}
										</a>
										{#if item.children}
											{#each item.children as child}
												<a
													href={child.href}
													class="block py-1 pr-3 pl-8 text-sm text-gray-600"
													on:click={handleLinkClick}
												>
													{child.label}
												</a>
											{/each}
										{/if}
									{/each}
								</div>
							{/each}
						</div>
					{/if}
				</div>

				<!-- Mobile Industries dropdown -->
				<div class="relative">
					<button
						type="button"
						class="flex justify-between w-full py-2 px-3 border-l-4 border-transparent hover:bg-gray-50"
						on:click={(e) => toggleMenu('mobile-industries', e)}
					>
						<span class="font-text font-medium">Industries</span>
						<svg
							class="{activeMenu === 'mobile-industries'
								? 'rotate-180'
								: ''} w-5 h-5 transition-transform duration-200"
							viewBox="0 0 20 20"
							fill="currentColor"
						>
							<path
								fill-rule="evenodd"
								d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
								clip-rule="evenodd"
							/>
						</svg>
					</button>

					{#if activeMenu === 'mobile-industries'}
						<div class="bg-gray-50 pl-6" transition:slide={{ duration: 200 }}>
							<!-- Manufacturing with submenu -->
							<a
								href="/manufacturing"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Manufacturing
							</a>
							<!-- Indented submenu items -->
							<a
								href="/food-manufacturing"
								class="block py-2 px-3 pl-6 text-sm text-gray-600"
								on:click={handleLinkClick}
							>
								Food Manufacturing
							</a>
							<a
								href="/aerospace-manufacturing"
								class="block py-2 px-3 pl-6 text-sm text-gray-600"
								on:click={handleLinkClick}
							>
								Aerospace Manufacturing
							</a>

							<a
								href="/medical-device-manufacturers"
								class="block py-2 px-3 pl-6 text-sm text-gray-600"
								on:click={handleLinkClick}
							>
								Medical Device Manufacturing
							</a>

							<a
								href="/consumer-product-manufacturing"
								class="block py-2 px-3 pl-6 text-sm text-gray-600"
								on:click={handleLinkClick}
							>
								Consumer Product Manufacturing
							</a>

							<a
								href="/professional-services-firms"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Professional Services
							</a>
							<a
								href="/engineering-and-architecture"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Engineering and Architecture
							</a>
							<a
								href="/distribution"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Distribution
							</a>
							<a
								href="/real-estate"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Real Estate
							</a>
						</div>
					{/if}
				</div>

				<!-- Mobile News dropdown -->
				<div class="relative">
					<button
						type="button"
						class="flex justify-between w-full py-2 px-3 border-l-4 border-transparent hover:bg-gray-50"
						on:click={(e) => toggleMenu('mobile-news', e)}
					>
						<span class="font-text font-medium">Resources</span>
						<svg
							class="{activeMenu === 'mobile-news'
								? 'rotate-180'
								: ''} w-5 h-5 transition-transform duration-200"
							viewBox="0 0 20 20"
							fill="currentColor"
						>
							<path
								fill-rule="evenodd"
								d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
								clip-rule="evenodd"
							/>
						</svg>
					</button>

					{#if activeMenu === 'mobile-news'}
						<div class="bg-gray-50 pl-6" transition:slide={{ duration: 200 }}>
							<a
								href="/news"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								News
							</a>
							<a
								href="/case-studies"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Case Studies
							</a>
							<a
								href="/cybersecurity-risk-assessment"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Cybersecurity Risk Assessment
							</a>
							<a
								href="/get-your-free-it-budget-tool"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Free IT Budget Tool
							</a>
						</div>
					{/if}
				</div>

				<!-- <a
					href="/news"
					class="block py-2 px-3 font-text font-light uppercase border-l-4 border-transparent"
					on:click={handleLinkClick}
				>
					News
				</a> -->

				<!-- <a
					href="/subscribe"
					class="block py-2 px-3 font-text font-light uppercase border-l-4 border-transparent"
					on:click={handleLinkClick}
				>
					Subscribe
				</a> -->

				<!-- Mobile Customers dropdown -->
				<div class="relative">
					<button
						type="button"
						class="flex justify-between w-full py-2 px-3 text-base font-medium border-l-4 border-transparent hover:bg-gray-50"
						on:click={(e) => toggleMenu('mobile-customers', e)}
					>
						<span class="font-text font-medium">Customers</span>
						<svg
							class="{activeMenu === 'mobile-customers'
								? 'rotate-180'
								: ''} w-5 h-5 transition-transform duration-200"
							viewBox="0 0 20 20"
							fill="currentColor"
						>
							<path
								fill-rule="evenodd"
								d="M5.22 8.22a.75.75 0 0 1 1.06 0L10 11.94l3.72-3.72a.75.75 0 1 1 1.06 1.06l-4.25 4.25a.75.75 0 0 1-1.06 0L5.22 9.28a.75.75 0 0 1 0-1.06Z"
								clip-rule="evenodd"
							/>
						</svg>
					</button>

					{#if activeMenu === 'mobile-customers'}
						<div class="bg-gray-50 pl-6" transition:slide={{ duration: 200 }}>
							<a
								href="https://get.teamviewer.com/consilien_qs"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Remote Connect
							</a>
							<a
								href="https://psa.consilien.com/support"
								class="block py-2 px-3 font-text font-light uppercase"
								on:click={handleLinkClick}
							>
								Login
							</a>
						</div>
					{/if}
				</div>
			</div>
		</div>
	{/if}
</nav>

<!-- <nav data-slice-type={slice.slice_type} data-slice-variation={slice.variation}>
	<ul class="main-menu">

	{#each slice.primary.parent as item}
	<li class="menu-item">
		{item.main_label}
		<ul class="submenu">
		{#each item.submenu as link (link.key)}
		<li class="submenu-item">
			<PrismicLink field={link} />
		</li>
		{/each}
	</ul>
</li>
	{/each}

</ul>
</nav> -->

<!-- <nav data-slice-type="{slice.slice_type}" data-slice-variation="{slice.variation}">
	<ul class="main-menu">
		<li class="menu-item">
			<PrismicLink field={slice.primary.main_link}>
				{slice.primary.main_label}
			</PrismicLink>

			{#if slice.primary.submenu && slice.primary.submenu.length > 0}
				<ul class="submenu">
					{#each slice.primary.submenu as subItem}
						<li class="submenu-item">
							<PrismicLink field={subItem.link}>
								{subItem.label}
							</PrismicLink>
						</li>
					{/each}
				</ul>
			{/if}
		</li>
	</ul>
</nav> -->

<style>
	.transition-transform {
		transition-property: transform;
	}

	.transition-all {
		transition-property: all;
	}
</style>
