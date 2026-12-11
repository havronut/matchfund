<script>
    import wip from '$lib/assets/imgs/wip.jpeg';
    import plot from "$lib/assets/imgs/plot.webp";
    import fluentDown from "$lib/assets/imgs/fluent-down-gray.png";
    import fluentUp from "$lib/assets/imgs/fluent-up-gray.png";
    import piechart from "$lib/assets/imgs/piechart.webp";
    import { onMount } from 'svelte';
    import { selectedFunds } from './stores.js';
    import { swipe } from 'svelte-gestures';

    export let whichSelectedFunds;

    let selectedId = 0;
    let currentFund = whichSelectedFunds[selectedId];

    const currencies = ["$", "CHF", "€", "£", "¥"]
    let currency;
    let risk;
    let cost;

    $: currentFund = whichSelectedFunds[selectedId % whichSelectedFunds.length];

    $: if (selectedId > -1) {
        currency = currencies[Math.floor(Math.random() * currencies.length)];
        risk = Math.floor(Math.random() * 4 + 2);
        cost = Math.floor(Math.random() * 2 + 1);
        }

    function swipeHandler(event) {
        console.log(event.detail.direction);
        if (event.detail.direction === 'top') {
            selectedId = (selectedId + 1) % whichSelectedFunds.length;
        } else if (event.detail.direction === 'bottom') {
            selectedId = (selectedId - 1 + whichSelectedFunds.length) % whichSelectedFunds.length;
        }
        console.log(selectedId);
        console.log(currentFund);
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
      cursor: pointer;
  }
</style>


<div class="card text-left m-5 bg-gray-100 shadow-white"  transition:blur
            use:swipe={{timeframe: 300, minSwipeDistance: 100}}
            on:swipe={swipeHandler}
>
        <div class="card-body"
            >
            <div class="text-5xl card-text text-right postition-absolute top-0 right-0 font-black py-5 pe-5" on:click={() => selectedFunds.set(null)}> x </div>
            <div class="w-full  position-absolute top-0" on:click={() => {selectedId = (selectedId - 1 + whichSelectedFunds.length) % whichSelectedFunds.length;}}>
            <figure><img src={fluentUp} class="w-40" alt="Loading..." /></figure>
            </div>
            <span class="card-title text-gray-800 mb-0 pb-0">{Object.values(currentFund)[0]}</span>
            <span class="card-text ms-5 text-2xl mb-0 text-gray-500 w-auto">{Object.keys(currentFund)[0]}</span>
            <div class="card-text m-5 flex text-center">
            <div class="w-auto m-5">
            <figure>
            <img src={piechart} class="w-72" alt="Loading..." />
            </figure>
            <figure class="text-right w-auto">
            <img src={plot} class="w-72" alt="Loading..." />
            </figure>
            </div>
            <div class="flex flex-col w-1/2 align-bottom text-right">
            <div class="stats row shadow w-28 h-24 m-5">

              <div class="stat place-items-center">
                <div class="stat-title">Risk</div>
                <div class="stat-value">{risk}%</div>
                <!-- <div class="stat-desc">From January 1st to February 1st</div> -->
              </div>
            </div>
            <div class="stats row shadow w-28 h-24 m-5">

              <div class="stat place-items-center">
                <div class="stat-title">Cost</div>
                <div class="stat-value">{cost}%</div>
                <!-- <div class="stat-desc text-secondary">↗︎ 40 (2%)</div> -->
              </div>
            </div>
            <div class="stats row shadow w-28 h-24 m-5">

              <div class="stat place-items-center">
                <div class="stat-title">Currency</div>
                <div class="stat-value">{currency}</div>
                <!-- <div class="stat-desc">↘︎ 90 (14%)</div> -->
              </div>

            </div>
            </div>
            </div>
            <div class="w-full" on:click={() => {selectedId = (selectedId + 1) % whichSelectedFunds.length;}
}>
            <figure><img src={fluentDown} class="w-40" alt="Loading..." /></figure>
            </div>

        </div>
</div>

