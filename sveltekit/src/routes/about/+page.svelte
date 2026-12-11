<script>
	import Look from "../../lib/look.svelte";
	import six from "$img/six.png";
	import start from "$img/start.svg";
    import { base } from "$app/paths";
</script>

<Look>
	<div class="flex justify-center my-40">
		<div class="flex flex-col items-center text-center gap-6 max-w-xl">
			<h1 class="text-5xl font-bold mx-5">
				You choose your values <br /> We match your funds
			</h1>

			<span class="">
				Your Vision, Your Investment: Discover Personalized, Ethical,
				Impactful Funds
			</span>

			<div class="flex gap-4">
				<a class="btn btn-primary" href="{base}/">
					Explore
					<i class="fa-solid fa-arrow-right text-sm"></i>
				</a>
			</div>
		</div>
	</div>

	<div
		class="flex-col-reverse justify-center lg:justify-between hero-content flex-col lg:flex-row-reverse mb-14 w-full"
	>
		<a href="https://www.six-group.com/en/home.html">
			<img
				alt="Six Logo"
				src={six}
				class="max-w-sm rounded-lg shadow-2xl justify-end"
			/>
		</a>
		<div>
			<h1 class="text-center lg:text-left text-5xl font-bold">
				ESG Data
			</h1>
			<p class="py-6 lg:mr-10 text-center lg:text-left">
				We worked with Environmental, Social, and Governance (ESG) data,
				provided by <b>SIX</b>, the Swiss Stock Exchange
			</p>
		</div>
	</div>

	<div
		class="flex-col-reverse lg:flex justify-between hero-content flex-col lg:flex-row mb-14 w-full"
	>
		<a href="https://www.startglobal.org/" class="w-60 h-20">
			<img alt="Start Logo" src={start} class="max-w-sm rounded-lg" />
		</a>
		<div>
			<h1 class="text-5xl font-bold text-center lg:text-right">
				Start Hack
			</h1>
			<p class="py-6 lg:ml-10 text-center lg:text-right">
				Thought, designed and prototiyped during the <b> 36h</b> of
				<b>Start Hack</b> 2024.
			</p>
		</div>
	</div>
</Look>
