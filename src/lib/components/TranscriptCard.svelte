<script lang="ts">
	const articleUrl =
		'https://www.latimes.com/california/story/2026-12-15/california-prisoners-smuggled-cell-phones-murders';
</script>

<section class="transcript-card" aria-labelledby="transcript-card-title">
	<h2 id="transcript-card-title">Johnny “Crow” Martinez</h2>

	<p class="transcript-card__note">
		Martinez, an inmate at Salinas Valley State Prison, has pleaded not guilty to charges of
		racketeering and murder. He told The Times that this audio, recorded on a California Department
		of Justice wiretap in 2017, was fabricated.
	</p>

	<h3 class="transcript-card__label">Transcript</h3>
	<blockquote class="transcript-card__quote">
		I’m going to have every single barrio in Orange County go down to Garnet. I’m going to hunt you
		guys down. And I’m going to pin you guys one by one. If it takes me a year to two years, it’s
		going to happen. ’Cause that’s just the way the ball bounces, homie. But I don’t want to do
		that, Lazy. I really don’t. You know, you seem like a good camarada. You’re with the program. So
		let’s get — hey, homie, lets tighten up the ship right here.
	</blockquote>

	<a class="transcript-card__source" href={articleUrl} target="_blank" rel="noopener noreferrer">
		Read the LA Times story
	</a>
</section>

<style>
	.transcript-card {
		box-sizing: border-box;
		max-width: 760px;
		margin: 2rem auto;
		padding: clamp(1.25rem, 3vw, 2rem);
		border: 1px solid #d8d8d8;
		border-radius: 16px;
		background: #f7f7f7;
		color: #171717;
		font-family: Arial, sans-serif;
	}

	.transcript-card h2 {
		margin: 0 0 0.5rem;
		font-size: clamp(1.5rem, 4vw, 1.75rem);
		line-height: 1.2;
	}

	.transcript-card__note {
		margin: 0 0 1.5rem;
		color: #5b5b5b;
		font-size: 1.05rem;
		line-height: 1.4;
	}

	.transcript-card__label {
		margin: 0 0 0.5rem;
		color: #5b5b5b;
		font-size: 0.9rem;
		font-weight: 700;
		letter-spacing: 0.04em;
		text-transform: uppercase;
	}

	.transcript-card__quote {
		margin: 0;
		font-size: clamp(1.2rem, 3vw, 1.35rem);
		line-height: 1.55;
	}

	.transcript-card__source {
		display: inline-block;
		margin-top: 1.25rem;
		color: #333;
		font-size: 0.95rem;
		text-decoration-thickness: 1px;
		text-underline-offset: 0.2em;
	}
</style>
