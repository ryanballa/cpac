<script>
	// TODO: swap in the real external petition URL before launch.
	const PETITION_URL = '#';

	const asks = [
		{ icon: '/images/icons/icon-ring.png', title: 'Public hours again', copy: 'Open lap swim, family swim, and drop-in hours outside the school day, just like before.' },
		{ icon: '/images/icons/icon-duck.png', title: 'Swim lessons for kids', copy: 'Bring back Park District learn-to-swim classes so every neighborhood kid gets water-safe.' },
		{ icon: '/images/icons/icon-flippers.png', title: 'Water aerobics & fitness', copy: 'Restore low-impact fitness classes for seniors and adults who relied on this pool.' },
		{ icon: '/images/icons/icon-lifejacket.png', title: 'Park District staffing', copy: 'Trained lifeguards and staff on deck, funded the way it always used to be.' }
	];

	const benefits = [
		{ title: 'Families & kids', copy: 'A safe, nearby place for families to cool off and spend time together all summer.' },
		{ title: 'Seniors & fitness', copy: 'Low-impact exercise that keeps our older neighbors active and social.' },
		{ title: 'Free heat relief', copy: 'A free way to beat Chicago summers in a neighborhood with few cooling options.' },
		{ title: 'A lifesaving skill', copy: 'Learning to swim shouldn’t depend on being able to pay for a membership elsewhere.' },
		{ title: 'Community pride', copy: 'An amenity our neighborhood already paid for, sitting empty when it could be full of life.' }
	];

	const timeline = [
		{ year: 'Then', title: 'Open to everyone', copy: 'For years, the pool inside Uplift Community High School was staffed by the Chicago Park District and open to residents outside school hours — lap swim, lessons, water aerobics, and more.' },
		{ year: '2020', title: 'The pandemic pause', copy: 'Like every CPS pool, it closed when schools shut down. That part made sense.' },
		{ year: 'Today', title: 'Still waiting', copy: 'Years later, the community hours have never come back. A five-lane, 25-yard pool sits unused while neighbors wait.' },
		{ year: 'Next', title: 'Reopened, with your help', copy: 'A renewed agreement between CPS and the Park District could bring public hours back. That’s what this petition asks for.' }
	];

	const gallery = [
		{ label: 'Uplift Community High School, home of the pool', src: '/images/uplift/exterior-sign.jpg' },
		{ label: 'Lane lines in the deep end', src: '/images/uplift/pool2.jpeg' },
		{ label: 'The shallow end, ready for swimmers', src: '/images/uplift/pool3.jpeg' },
		{ label: 'Kids at a past swim lesson', src: null },
		{ label: 'Neighbors using the pool, pre-2020', src: null }
	];

	const bubblePositions = Array.from({ length: 14 }, (_, i) => ({
		left: Math.round((i * 137) % 100),
		delay: +(((i * 0.37) % 6).toFixed(2)),
		duration: 6 + ((i * 3) % 7),
		size: 8 + ((i * 5) % 18)
	}));

	function reveal(node) {
		const observer = new IntersectionObserver(
			(entries) => {
				entries.forEach((entry) => {
					if (entry.isIntersecting) {
						node.classList.add('is-visible');
						observer.unobserve(node);
					}
				});
			},
			{ threshold: 0.15 }
		);
		observer.observe(node);
		return {
			destroy() {
				observer.disconnect();
			}
		};
	}
</script>

<svelte:head>
	<title>Reopen the Uplift Pool | Clarendon Park Advisory Council</title>
	<meta
		name="description"
		content="Join the campaign to bring back public swim hours at the Uplift Community High School pool in Uptown, Chicago."
	/>
</svelte:head>

<div class="pool-page">
	<!-- HERO -->
	<section class="hero">
		<div class="hero__bubbles" aria-hidden="true">
			{#each bubblePositions as b}
				<span
					class="bubble"
					style="left:{b.left}%; animation-delay:{b.delay}s; animation-duration:{b.duration}s; width:{b.size}px; height:{b.size}px;"
				/>
			{/each}
		</div>

		<div class="sun" aria-hidden="true">
			<span class="sun__rays" />
			<span class="sun__face" />
		</div>

		<img
			class="float-toy float-toy--duck"
			src="/images/icons/icon-duck.png"
			alt=""
			aria-hidden="true"
		/>
		<img
			class="float-toy float-toy--ring"
			src="/images/icons/icon-ring.png"
			alt=""
			aria-hidden="true"
		/>

		<div class="hero__content">
			<p class="hero__eyebrow">A Clarendon Park Advisory Council campaign</p>
			<h1 class="hero__title">Let's bring back the<br /><span>Uplift Pool.</span></h1>
			<p class="hero__subtitle">
				A full five-lane pool sits closed inside Uplift Community High School in Uptown &mdash;
				once open to the whole neighborhood outside school hours, staffed by the Chicago Park
				District. It hasn't reopened to residents since the pandemic. Let's show there's demand
				to change that.
			</p>
			<a class="cta-button" href={PETITION_URL}>Sign the petition</a>
			<p class="hero__note">You'll be taken to our external petition page.</p>
		</div>

		<div class="wave-divider wave-divider--hero" aria-hidden="true">
			<svg viewBox="0 0 1200 120" preserveAspectRatio="none">
				<path
					d="M0,40 C150,100 350,0 600,50 C850,100 1050,10 1200,50 L1200,120 L0,120 Z"
				/>
			</svg>
		</div>
	</section>

	<!-- THE STORY -->
	<section class="story">
		<div class="story__grid">
			<div class="story__copy reveal" use:reveal>
				<h2>A pool the neighborhood already paid for</h2>
				<p>
					Inside Uplift Community High School, at 900 W Wilson Ave, there's an indoor pool
					built for community use. At 25 yards, five lanes, and three to twelve feet deep, it's
					perfect for a variety of swimming programming.
				</p>
				<p>
					For years, the Chicago Park District staffed public hours outside the school day:
					lap swim, family swim, learn-to-swim classes, water aerobics. When CPS pools closed
					during the pandemic, this one closed too. Unlike many others, the community hours
					here have never come back.
				</p>
			</div>
			<div class="story__image reveal" use:reveal>
				<figure class="photo-tile">
					<img
						src="/images/uplift/pool1.jpeg"
						alt="The Uplift Community High School pool, with lane lines and a shallow end"
					/>
					<figcaption>Inside the Uplift pool today</figcaption>
				</figure>
			</div>
		</div>
	</section>

	<!-- WHAT WE'RE ASKING FOR -->
	<section class="asks">
		<h2 class="section-heading reveal" use:reveal>What we're asking for</h2>
		<div class="asks__grid">
			{#each asks as ask, i}
				<div class="ask-card reveal" use:reveal style="--delay:{i * 0.1}s">
					<img class="ask-card__icon" src={ask.icon} alt="" aria-hidden="true" />
					<h3>{ask.title}</h3>
					<p>{ask.copy}</p>
				</div>
			{/each}
		</div>
	</section>

	<!-- WHY IT MATTERS -->
	<section class="benefits">
		<h2 class="section-heading reveal" use:reveal>Why it matters</h2>
		<div class="benefits__grid">
			{#each benefits as b, i}
				<div class="benefit-card reveal" use:reveal style="--delay:{i * 0.08}s">
					<h3>{b.title}</h3>
					<p>{b.copy}</p>
				</div>
			{/each}
		</div>
	</section>

	<!-- TIMELINE -->
	<section class="timeline">
		<h2 class="section-heading section-heading--light reveal" use:reveal>
			Then, now, and what's next
		</h2>
		<div class="timeline__track">
			<div class="timeline__line" aria-hidden="true" />
			{#each timeline as t, i}
				<div
					class="timeline__item reveal"
					class:timeline__item--right={i % 2 === 1}
					use:reveal
					style="--delay:{i * 0.12}s"
				>
					<div class="timeline__marker" aria-hidden="true">{i + 1}</div>
					<div class="timeline__card">
						<span class="timeline__year">{t.year}</span>
						<h3>{t.title}</h3>
						<p>{t.copy}</p>
					</div>
				</div>
			{/each}
		</div>
	</section>

	<!-- GALLERY -->
	<section class="gallery">
		<h2 class="section-heading reveal" use:reveal>Help us tell the story</h2>
		<p class="gallery__intro reveal" use:reveal>
			Have a photo of the pool, past swim lessons, or the building? We'd love to add it here.
		</p>
		<div class="gallery__grid">
			{#each gallery as item, i}
				{#if item.src}
					<figure class="photo-tile reveal" use:reveal style="--delay:{i * 0.08}s">
						<img src={item.src} alt={item.label} />
						<figcaption>{item.label}</figcaption>
					</figure>
				{:else}
					<div class="img-placeholder reveal" use:reveal style="--delay:{i * 0.08}s">
						<span class="img-placeholder__label">Add photo: {item.label}</span>
					</div>
				{/if}
			{/each}
		</div>
	</section>

	<!-- FINAL CTA -->
	<section class="final-cta">
		<div class="wave-divider wave-divider--cta" aria-hidden="true">
			<svg viewBox="0 0 1200 120" preserveAspectRatio="none">
				<path
					d="M0,60 C200,0 400,110 600,60 C800,10 1000,100 1200,40 L1200,0 L0,0 Z"
				/>
			</svg>
		</div>
		<div class="final-cta__bubbles" aria-hidden="true">
			{#each bubblePositions.slice(0, 8) as b}
				<span
					class="bubble bubble--light"
					style="left:{b.left}%; animation-delay:{b.delay}s; animation-duration:{b.duration}s; width:{b.size}px; height:{b.size}px;"
				/>
			{/each}
		</div>
		<div class="final-cta__content reveal" use:reveal>
			<h2>Dive in with us</h2>
			<p>
				Add your name to show the Park District and CPS that Uptown wants this pool open to
				residents again.
			</p>
			<a class="cta-button cta-button--large" href={PETITION_URL}>Sign the petition</a>
		</div>
	</section>
</div>

<style lang="scss">
	$pool-deep: #0a4d78;
	$pool-blue: #1792d2;
	$pool-light: #e4f6fb;
	$pool-sand: #fff8ec;
	$pool-sun: #ffd23f;
	$pool-coral: #ff6b6b;
	$pool-seafoam: #d6f3ee;

	.pool-page {
		overflow-x: hidden;
		color: #16303f;
	}

	.section-heading {
		text-align: center;
		font-size: clamp(1.75rem, 3vw, 2.5rem);
		margin: 0 0 2.5rem;
		color: $pool-deep;

		&--light {
			color: #fff;
		}
	}

	/* ---------- shared reveal-on-scroll ---------- */
	.reveal {
		opacity: 0;
		transform: translateY(32px);
		transition: opacity 0.7s ease, transform 0.7s ease;
		transition-delay: var(--delay, 0s);

		&:global(.is-visible) {
			opacity: 1;
			transform: none;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.reveal {
			opacity: 1;
			transform: none;
			transition: none;
		}
	}

	/* ---------- CTA button ---------- */
	.cta-button {
		display: inline-flex;
		align-items: center;
		gap: 0.5em;
		background: $pool-coral;
		color: #fff;
		font-weight: 700;
		font-size: 1.1rem;
		padding: 0.9em 1.9em;
		border-radius: 999px;
		text-decoration: none;
		box-shadow: 0 10px 25px rgba(255, 107, 107, 0.45);
		transition: transform 0.2s ease, box-shadow 0.2s ease;

		&:hover,
		&:focus-visible {
			transform: translateY(-3px) scale(1.03);
			box-shadow: 0 14px 30px rgba(255, 107, 107, 0.55);
		}

		&--large {
			font-size: 1.3rem;
			padding: 1.1em 2.4em;
		}
	}

	/* ---------- HERO ---------- */
	.hero {
		position: relative;
		min-height: 92vh;
		display: flex;
		align-items: center;
		justify-content: center;
		text-align: center;
		padding: 6rem 1.5rem 9rem;
		background: linear-gradient(180deg, #58c7ea 0%, $pool-blue 55%, $pool-deep 100%);
		isolation: isolate;
	}

	.hero__content {
		position: relative;
		z-index: 2;
		max-width: 46rem;
		color: #fff;
	}

	.hero__eyebrow {
		max-width: none;
		text-transform: uppercase;
		letter-spacing: 0.08em;
		font-size: 0.85rem;
		font-weight: 700;
		color: $pool-sun;
		margin-bottom: 0.75rem;
	}

	.hero__title {
		font-size: clamp(2.2rem, 6vw, 4rem);
		line-height: 1.1;
		margin: 0 0 1.25rem;
		font-weight: 800;
		text-shadow: 0 4px 18px rgba(0, 0, 0, 0.25);

		span {
			color: $pool-sun;
		}
	}

	.hero__subtitle {
		font-size: clamp(1rem, 2vw, 1.2rem);
		line-height: 1.6;
		margin: 0 auto 2rem;
		color: #eaf7ff;
	}

	.hero__note {
		max-width: none;
		margin-top: 0.75rem;
		font-size: 0.8rem;
		color: #cde8f4;
	}

	.sun {
		position: absolute;
		top: 8%;
		right: 8%;
		width: clamp(70px, 10vw, 120px);
		height: clamp(70px, 10vw, 120px);
		z-index: 1;
	}

	.sun__face {
		position: absolute;
		inset: 12%;
		border-radius: 50%;
		background: radial-gradient(circle at 35% 30%, lighten($pool-sun, 8%) 0%, $pool-sun 55%, darken($pool-sun, 8%) 100%);
		box-shadow: 0 0 0 6px rgba(255, 255, 255, 0.15);
		animation: sun-pulse 4s ease-in-out infinite;
	}

	.sun__rays {
		position: absolute;
		inset: -40%;
		background: radial-gradient(circle, rgba(255, 210, 63, 0.35) 0%, rgba(255, 210, 63, 0) 70%);
		border-radius: 50%;
		animation: sun-spin 20s linear infinite;
	}

	@keyframes sun-pulse {
		0%,
		100% {
			transform: scale(1);
		}
		50% {
			transform: scale(1.08);
		}
	}

	@keyframes sun-spin {
		from {
			transform: rotate(0deg);
		}
		to {
			transform: rotate(360deg);
		}
	}

	.float-toy {
		position: absolute;
		width: clamp(60px, 8vw, 96px);
		height: auto;
		z-index: 1;
		animation: bob 5s ease-in-out infinite;
		filter: drop-shadow(0 10px 12px rgba(0, 0, 0, 0.25));

		&--duck {
			bottom: 24%;
			left: 7%;
			width: clamp(56px, 7vw, 88px);
			animation-duration: 5.5s;
		}

		&--ring {
			bottom: 16%;
			right: 10%;
			width: clamp(48px, 6vw, 76px);
			animation-duration: 4.5s;
			animation-delay: 0.8s;
		}
	}

	@keyframes bob {
		0%,
		100% {
			transform: translateY(0) rotate(-6deg);
		}
		50% {
			transform: translateY(-22px) rotate(6deg);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.sun__face,
		.sun__rays,
		.float-toy {
			animation: none;
		}
	}

	/* bubbles */
	.hero__bubbles,
	.final-cta__bubbles {
		position: absolute;
		inset: 0;
		z-index: 1;
		pointer-events: none;
		overflow: hidden;
	}

	.bubble {
		position: absolute;
		bottom: -40px;
		border-radius: 50%;
		background: rgba(255, 255, 255, 0.35);
		border: 1px solid rgba(255, 255, 255, 0.5);
		animation: rise linear infinite;

		&--light {
			background: rgba(255, 255, 255, 0.55);
		}
	}

	@keyframes rise {
		0% {
			transform: translateY(0) translateX(0);
			opacity: 0;
		}
		10% {
			opacity: 0.9;
		}
		100% {
			transform: translateY(-115vh) translateX(10px);
			opacity: 0;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.bubble {
			animation: none;
			display: none;
		}
	}

	/* wave dividers */
	.wave-divider {
		position: absolute;
		left: 0;
		width: 100%;
		line-height: 0;

		svg {
			width: 100%;
			height: 90px;
			display: block;
		}

		&--hero {
			bottom: 0;

			path {
				fill: $pool-sand;
			}
		}

		&--cta {
			top: -1px;

			path {
				fill: $pool-coral;
			}
		}
	}

	/* ---------- STORY ---------- */
	.story {
		background: $pool-sand;
		padding: 5rem 1.5rem;
	}

	.story__grid {
		max-width: 64rem;
		margin: 0 auto;
		display: grid;
		gap: 2.5rem;
		grid-template-columns: 1.1fr 0.9fr;
		align-items: center;
	}

	.story__copy {
		h2 {
			color: $pool-deep;
			font-size: clamp(1.5rem, 3vw, 2.1rem);
			margin-top: 0;
		}

		p {
			line-height: 1.7;
		}
	}

	.img-placeholder {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 0.75rem;
		min-height: 200px;
		border: 3px dashed darken($pool-blue, 5%);
		border-radius: 1rem;
		background: rgba(23, 146, 210, 0.07);
		color: $pool-deep;
		text-align: center;
		padding: 1.5rem;

		&__label {
			font-size: 0.9rem;
			font-weight: 600;
			max-width: 14rem;
		}
	}

	.photo-tile {
		position: relative;
		margin: 0;
		border-radius: 1rem;
		overflow: hidden;
		aspect-ratio: 4 / 3;
		box-shadow: 0 10px 24px rgba(10, 77, 120, 0.15);

		img {
			display: block;
			width: 100%;
			height: 100%;
			object-fit: cover;
		}

		figcaption {
			position: absolute;
			left: 0;
			right: 0;
			bottom: 0;
			padding: 1.5rem 0.9rem 0.6rem;
			background: linear-gradient(0deg, rgba(10, 30, 45, 0.78), transparent);
			color: #fff;
			font-size: 0.85rem;
			font-weight: 600;
			text-align: left;
		}
	}

	@media (max-width: 768px) {
		.story__grid {
			grid-template-columns: 1fr;
		}
	}

	/* ---------- ASKS ---------- */
	.asks {
		background: $pool-seafoam;
		padding: 5rem 1.5rem;
	}

	.asks__grid {
		max-width: 72rem;
		margin: 0 auto;
		display: grid;
		gap: 1.75rem;
		grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
	}

	.ask-card {
		background: #fff;
		border-radius: 1rem;
		padding: 1.75rem 1.5rem;
		box-shadow: 0 10px 24px rgba(10, 77, 120, 0.08);
		transition: transform 0.25s ease, box-shadow 0.25s ease;

		&:hover {
			transform: translateY(-6px);
			box-shadow: 0 16px 30px rgba(10, 77, 120, 0.14);
		}

		&__icon {
			display: block;
			width: 56px;
			height: 56px;
			object-fit: contain;
			margin: 0 auto 0.75rem;
		}

		h3 {
			margin: 0 0 0.5rem;
			color: $pool-deep;
			font-size: 1.1rem;
		}

		p {
			margin: 0;
			font-size: 0.95rem;
			line-height: 1.55;
		}
	}

	/* ---------- BENEFITS ---------- */
	.benefits {
		background: #fff;
		padding: 5rem 1.5rem;
	}

	.benefits__grid {
		max-width: 76rem;
		margin: 0 auto;
		display: grid;
		gap: 1.75rem;
		grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
	}

	.benefit-card {
		text-align: center;
		padding: 1.5rem 1rem;
		border-radius: 1rem;
		background: $pool-light;

		h3 {
			margin: 0 0 0.4rem;
			color: $pool-deep;
			font-size: 1.05rem;
		}

		p {
			margin: 0;
			font-size: 0.9rem;
			line-height: 1.5;
		}
	}

	/* ---------- TIMELINE ---------- */
	.timeline {
		background: linear-gradient(180deg, $pool-deep, #0c3a57);
		padding: 5rem 1.5rem 6rem;
		color: #fff;
	}

	.timeline__track {
		position: relative;
		max-width: 50rem;
		margin: 0 auto;
	}

	.timeline__line {
		position: absolute;
		left: 28px;
		top: 0;
		bottom: 0;
		width: 4px;
		background: repeating-linear-gradient(
			180deg,
			rgba(255, 255, 255, 0.5) 0,
			rgba(255, 255, 255, 0.5) 10px,
			transparent 10px,
			transparent 20px
		);
	}

	.timeline__item {
		position: relative;
		display: flex;
		gap: 1.25rem;
		align-items: flex-start;
		margin-bottom: 2.5rem;
		padding-left: 0;
	}

	.timeline__marker {
		flex: none;
		width: 58px;
		height: 58px;
		border-radius: 50%;
		background: $pool-sun;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 1.4rem;
		font-weight: 800;
		color: $pool-deep;
		box-shadow: 0 0 0 6px rgba(255, 210, 63, 0.25);
	}

	.timeline__card {
		background: rgba(255, 255, 255, 0.08);
		border: 1px solid rgba(255, 255, 255, 0.15);
		border-radius: 0.9rem;
		padding: 1.25rem 1.5rem;
		flex: 1;
	}

	.timeline__year {
		display: inline-block;
		font-weight: 800;
		color: $pool-sun;
		font-size: 0.85rem;
		letter-spacing: 0.05em;
		text-transform: uppercase;
		margin-bottom: 0.3rem;
	}

	.timeline__card h3 {
		margin: 0 0 0.4rem;
		font-size: 1.15rem;
	}

	.timeline__card p {
		margin: 0;
		line-height: 1.6;
		color: #dff1fa;
	}

	@media (min-width: 769px) {
		.timeline__line {
			left: 50%;
			transform: translateX(-50%);
		}

		.timeline__item {
			width: calc(50% - 2rem);

			&--right {
				margin-left: calc(50% + 2rem);
			}
		}

		.timeline__item:not(.timeline__item--right) {
			flex-direction: row-reverse;
			text-align: right;
		}
	}

	/* ---------- GALLERY ---------- */
	.gallery {
		background: $pool-sand;
		padding: 5rem 1.5rem;
		text-align: center;
	}

	.gallery__intro {
		max-width: 36rem;
		margin: 0 auto 2.5rem;
		color: #3a5367;
	}

	.gallery__grid {
		max-width: 64rem;
		margin: 0 auto;
		display: grid;
		gap: 1.5rem;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
	}

	/* ---------- FINAL CTA ---------- */
	.final-cta {
		position: relative;
		background: linear-gradient(160deg, $pool-coral, #ff9472);
		padding: 7rem 1.5rem 5rem;
		text-align: center;
		color: #fff;
		overflow: hidden;
	}

	.final-cta__content {
		position: relative;
		z-index: 2;
		max-width: 36rem;
		margin: 0 auto;

		h2 {
			font-size: clamp(1.8rem, 4vw, 2.5rem);
			margin-top: 0;
		}

		p {
			line-height: 1.6;
			margin-bottom: 2rem;
		}
	}

	.final-cta .cta-button {
		background: #fff;
		color: $pool-coral;
		box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);

		&:hover,
		&:focus-visible {
			box-shadow: 0 14px 30px rgba(0, 0, 0, 0.28);
		}
	}
</style>
