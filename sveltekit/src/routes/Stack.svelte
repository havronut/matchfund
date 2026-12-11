<script>
	import { selectedFunds } from "./stores.js";
	import wip from "$lib/assets/imgs/wip.jpeg";
	import fluent from "$lib/assets/imgs/fluent-down.png";
	import { onMount } from "svelte";
	// import {random} from "@sveu/shared/math"
	// import { flip } from 'svelte/animate';

	export let row;

	let randomE;
	let randomS;
	let randomG;
	let flipped = true;

	const cardColor = [
		"bg-gray-200",
		"bg-gray-300",
		"bg-gray-400",
		"bg-gray-500",
		"bg-gray-600",
	];

	onMount(() => {
		randomE = parseInt(Math.random() * 100);
		randomS = parseInt(Math.random() * 100);
		randomG = parseInt(Math.random() * 100);
	});

	function selectFund() {
		selectedFunds.update((value) => row.funds);
	}
</script>

<style>
  .card-title {
    font-size: 2.5rem;
    line-height: 1.5;
    margin: 2rem;
    font-weight: 700;
    font-style: italic;
  }

  .card {
      transition: transform 0.5s;
      /* transform-style: preserve-3d; */
      cursor: pointer;
      /* transform: rotateY(180deg); */
       /* backface-visibility: hidden; */

  }


  .mute {
      bg-color: none;
      fg-color: #aaaaaa;
      border: none;
  }
  
  .radialE {
      /* background-color: #12cd89; */
      /* border-color: #12cd89; */
      color: #104e43;
      /* color: #b2e2b3; */
      background-color: #9DBF9E;
      border-color: #9DBF9E;
      /* color: #4C9A2A; */
  }

  .radialS {
      background-color: #ccddff;
      border-color: #ccddff;
      color: #003366;
  }

  .radialG {
      background-color: #e6e6fa;
      border-color: #e6e6fa;
      color: #624061;
  }

  /*     fg-color: #177108; */
  /*     fg-color: #F3911D; */
  /*     fg-color: #236AD4; */
  /*     fg-color: #FB8500; */
  /*     fg-color: #023047; */
  /*     fg-color: #E36414; */
  /*     fg-color: #0F4C5C; */
  /*     fg-color: #5F0F40; */
  /*     fg-color: #014f86; */
  /*     fg-color: #4d194d; */
</style>


<div class="stack text-left m-5">
	{#each cardColor.slice(0, Math.min(cardColor.length, Math.ceil(row.funds.length / 3))) as color}
		<div
			class="card image-full my-6 {color} shadow-white"
			on:click={() => (flipped = !flipped)}
			transition:blur
		>
			{#if flipped}
				<figure>
					<img src={wip} class="mb-5 ms-0" alt="Loading..." />
				</figure>
				<div class="card-body">
					<div class="text-2xl font-bold text-gray-200 card-text text-right mt-5 w-full">
						Number of funds: {row.funds.length}
					</div>
					<h1 class="card-title text-gray-100 w-80">{row.title}</h1>
					<div class="card-text text-center m-5">
						<!-- {#if randomE && randomS && randomG} -->
							<!-- class="radial-progress m-1 text-green-800 bg-green-300 border-green-300 border-8" -->
						<div
							class="radial-progress m-1 border-8 {(randomE > 65 ? 'radialE':'mute')}"
							style="--value:{randomE}; --size:8rem; --thickness: 0.5rem;"
							role="progressbar"
						>
							<span class="font-bold">Ecology</span>
						</div>
							<!-- class="radial-progress m-1 text-orange-500 bg-orange-200 border-orange-200 border-8" -->
						<div
							class="radial-progress m-1 border-8 {(randomS > 65 ? 'radialS':'mute')}"
							style="--value:{randomS}; --size:8rem; --thickness: 0.5rem;"
							role="progressbar"
						>
							<span class="font-bold">Social</span>
						</div>
							<!-- class="radial-progress m-1 text-purple-600 bg-purple-300 border-purple-300 border-8" -->
						<div
							class="radial-progress m-1 border-8 {(randomG > 65 ? 'radialG':'mute')}"
							style="--value:{randomG}; --size:8rem; --thickness: 0.5rem;"
							role="progressbar"
						>
							<span class="font-bold">Governance</span>
						</div>
					</div>
				</div>
			{:else}
				<!-- <div class="card my-6 {color} shadow-white back"> -->
				<div class="card-body">
					<h1 class="card-title text-gray-100 w-96 my-5">
						{row.title}
					</h1>
					<ul class="list-disc w-96 m-6 text-xl">
						{#each row.description as desc}
							<li class="mb-5">{desc}</li>
						{/each}
					</ul>
					<div
						class="card-text text-center m-5 w-full"
						on:click={selectFund}
					>
						<span class="italic text-2xl">View funds</span>
						<figure>
							<img
								src={fluent}
								class="m-2 "
								alt="Loading..."
							/>
						</figure>
					</div>
				</div>
				<!-- </div> -->
			{/if}
		</div>
	{/each}
</div>

