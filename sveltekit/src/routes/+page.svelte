<script>
	import { onMount } from "svelte";
	// import { PUBLIC_PYAPI_URL } from "$env/static/public";
	import Stack from "./Stack.svelte";
	import Funds from "./Funds.svelte";
	import { selectedFunds } from "./stores.js";
	import Look from "../lib/look.svelte";
	let isSelectedFunds;

	selectedFunds.subscribe((value) => {
		isSelectedFunds = value;
	});

	// let data;
  export let data;

  let filterData;

	// async function getCollection() {
	// 	let result = await fetch(PUBLIC_PYAPI_URL + "/pyapi/collections");
	// 	return await result.json();
	// }
	//
	// onMount(async () => {
	// 	data = await getCollection();
	// 	console.log(data);
	// 	console.log(Array(data[0].funds.length));
	// });
</script>

<Look>
	<div class="w-full text-center">
		<div class="w-full">
			{#if !isSelectedFunds}
				{#if data.data}
                                <label class="input input-ghost flex position-fixed top-10 right-20 items-center gap-2">
                      <input type="text" class="grow" placeholder="Filter..." bind:value={filterData}/>
                      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" class="w-4 h-4 opacity-70"><path fill-rule="evenodd" d="M9.965 11.026a5 5 0 1 1 1.06-1.06l2.755 2.754a.75.75 0 1 1-1.06 1.06l-2.755-2.754ZM10.5 7a3.5 3.5 0 1 1-7 0 3.5 3.5 0 0 1 7 0Z" clip-rule="evenodd" /></svg>
</label>
					{#each filterData ? data.data.filter((val) => val.title.toUpperCase().includes(filterData.toUpperCase())) : data.data as row}
						<Stack {row} />
					{/each}
				{/if}
			{:else}
				<Funds whichSelectedFunds={isSelectedFunds} />
			{/if}
		</div>
	</div>
</Look>
