<svelte:head>
	<title>Treeland</title>
	<meta name="description" content="Treeland — software development firm." />
</svelte:head>

<main>
	<div class="intro">
		<p class="eyebrow">Software development firm</p>
		<h1>Treeland</h1>
	</div>

	<footer>
		<p>
			Marcus Sand &copy; {new Date().getFullYear()} · Treeland · CVR 43411764 · Stilledal 42, St. Th.,
			2720 Vanløse, Denmark · <span class="email" aria-label="Email address"></span>
		</p>
	</footer>
</main>

<style>
	main {
		min-height: 100svh;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 2rem 1.5rem 1rem;
		background: #101210;
		color: #f3f4ef;
		text-align: center;
	}

	.intro {
		margin: auto;
	}

	.eyebrow {
		margin: 0 0 0.8rem;
		color: #a7b49b;
		font-size: 0.8rem;
		letter-spacing: 0.16em;
		text-transform: uppercase;
	}

	h1 {
		margin: 0;
		font-size: clamp(3.5rem, 12vw, 7rem);
		font-weight: 500;
		letter-spacing: -0.07em;
	}

	footer {
		width: min(100%, 72rem);
		padding: 1.25rem 0.5rem 0.5rem;
		border-top: 1px solid rgb(255 255 255 / 10%);
		color: #a4a69f;
	}

	footer p {
		margin: 0;
		font-size: 0.7rem;
		letter-spacing: 0.04em;
		line-height: 1.6;
	}

	.email::before,
	.email::after {
		opacity: 0;
		animation: show-email 1ms linear 350ms forwards;
	}

	.email::before {
		content: 'contact';
	}

	.email::after {
		content: '@treeland.io';
	}

	@keyframes show-email {
		to {
			opacity: 1;
		}
	}
</style>
