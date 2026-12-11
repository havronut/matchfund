<script>
    import { base } from "$app/paths";
	import favicon from "$img/favicon.png";
</script>

<div class="drawer">
	<input id="my-drawer-3" type="checkbox" class="drawer-toggle" />

	<div class="drawer-content flex flex-col">
		<!-- Navbar -->
		<div class="w-full navbar bg-base-300 flex justify-center items-center">
			<div class="max-w-5xl w-full flex justify-between items-center">
				<div class="flex lg:flex-1">
					<a class="btn btn-ghost text-lg" href="{base}/">
						<img alt="Logo" src={favicon} class="w-8" />
						MatchFund
					</a>
				</div>
				<div class="flex-1 justify-end text-center hidden lg:flex">
					<ul class="menu menu-horizontal justify-center">
						<li><a href="{base}/">Home</a></li>
						<li><a href="{base}/about">About</a></li>
						<li><a href="{base}/team">Team</a></li>
					</ul>
				</div>

				<div class="flex-1 flex justify-end lg:hidden">
					<label for="my-drawer-3" class="btn btn-square btn-ghost">
						<svg
							xmlns="http://www.w3.org/2000/svg"
							fill="none"
							viewBox="0 0 24 24"
							class="inline-block w-6 h-6 stroke-current"
						>
							<path
								stroke-linecap="round"
								stroke-linejoin="round"
								stroke-width="2"
								d="M4 6h16M4 12h16m-16 6h16"
							></path>
						</svg>
					</label>
				</div>
			</div>
		</div>

		<!-- Page content here -->
		<div class="flex justify-center items-center min-h-dvh test">
			<div class="max-w-5xl w-full">
				<slot />
			</div>
		</div>
	</div>

	<div class="drawer-side z-50">
		<label for="my-drawer-3" class="drawer-overlay"></label>
		<ul class="menu p-4 w-60 min-h-full bg-base-200">
			<!-- Sidebar content here -->
			<div class="flex justify-between p-2">
				<!-- Logo -->
				<a class="btn btn-ghost text-lg" href="{base}/">
					<img alt="Logo" src={favicon} class="w-8" />
					MatchFund
				</a>
			</div>

			<div class="flex flex-col pt-4">
				<li><a href="{base}/">Home</a></li>
				<li><a href="{base}/about">About</a></li>
				<li><a href="{base}/team">Team</a></li>
			</div>
		</ul>
	</div>
</div>

<footer class="footer footer-center p-10 bg-base-200 text-base-content rounded">
	<nav class="grid grid-flow-col gap-4">
		<a href="{base}/">Home</a>
		<a href="{base}/about">About</a>
		<a href="{base}/team">Team</a>
	</nav>
	<hr class="h-px w-40 b0 bg-primary dark:bg-gray-700" />
	<aside class="mb-10">
		<p>Copyright © 2024 - All right reserved by us</p>
	</aside>
</footer>
