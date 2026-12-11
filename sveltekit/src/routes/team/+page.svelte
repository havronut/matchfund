<script>
	import Look from "../../lib/look.svelte";
	import ari from "$img/ari.jpeg";
	import sau from "$img/sau.jpeg";
	import caro from "$img/caro.jpg";
	import mimmo from "$img/mimmo.jpg";
	import makkero from "$img/makkero.jpg";
</script>

<Look>
	<div class="flex flex-col items-center gap-8">
		<h1 class="text-5xl font-bold">The team</h1>

		<!-- Team -->
		<div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
			<!-- Member -->
			<div class="flex gap-4">
				<!-- Photo -->

				<img
					alt="Logo"
					src={ari}
					class="rounded-full w-16 h-16 object-cover"
				/>

				<div class="flex flex-col gap-2">
					<!-- Name -->
					<h3 class="font-bold">Arianna Pagani</h3>

					<!-- Role -->
					<span class="text-sm">Masterchief</span>
				</div>
			</div>

			<!-- Member -->
			<div class="flex gap-4">
				<!-- Photo -->
				<img
					alt="Logo"
					src={caro}
					class="rounded-full w-16 h-16 object-cover"
				/>

				<div class="flex flex-col gap-2">
					<!-- Name -->
					<h3 class="font-bold">Caroline Bianchi</h3>

					<span class="text-sm">Ready for 5km</span>
				</div>
			</div>

			<!-- Member -->
			<div class="flex gap-4">
				<!-- Photo -->
				<img
					alt="Logo"
					src={mimmo}
					class="rounded-full w-16 h-16 object-cover"
				/>

				<div class="flex flex-col gap-2">
					<!-- Name -->
					<h3 class="font-bold">Michele Pagani</h3>

					<!-- Role -->
					<span class="text-sm">Man of Linux</span>
				</div>
			</div>

			<!-- Member -->
			<div class="flex gap-4">
				<!-- Photo -->
				<img
					alt="Logo"
					src={sau}
					class="rounded-full w-16 h-16 object-cover"
				/>
				<div class="flex flex-col gap-2">
					<!-- Name -->
					<h3 class="font-bold">Leonardo Saurwein</h3>

					<!-- Role -->
					<span class="text-sm">Looking for good food</span>
				</div>
			</div>

			<!-- Member -->
			<div class="flex gap-4">
				<!-- Photo -->
				<img
					alt="Logo"
					src={makkero}
					class="rounded-full w-16 h-16 object-cover"
				/>
				<div class="flex flex-col gap-2">
					<!-- Name -->
					<h3 class="font-bold">Makkero</h3>

					<!-- Role -->
					<span class="text-sm">The Mascotte</span>
				</div>
			</div>
		</div>
	</div>
</Look>
