<script>
	let isMenuOpen = false;

	function toggleMenu() {
		isMenuOpen = !isMenuOpen;
		if (typeof document !== 'undefined') {
			if (isMenuOpen) document.body.style.overflow = 'hidden';
			else document.body.style.overflow = '';
		}
	}

	function closeMenu() {
		isMenuOpen = false;
		if (typeof document !== 'undefined') {
			document.body.style.overflow = '';
		}
	}

	const heroCards = [
		{ title: 'Giorgia', subtitle: 'Signature portrait', image: '/editorial/signature-portrait.jpg' },
		{ title: 'Bold energy', subtitle: 'Color study', image: '/editorial/landing-2.jpg' },
		{ title: 'Dominant woman', subtitle: 'Night edit', image: '/editorial/night-edit.jpg' }
	];

	const featureCards = [
		{
			title: 'Globetrotter',
			copy: 'Always ready for new places and unforgettable connections.',
			image: '/editorial/globetrotter.jpg'
		},
		{
			title: 'Elegant',
			copy: 'Elegance, attitude, and presence.',
			image: '/editorial/highlight-2.jpg'
		},
		{
			title: 'International',
			copy: 'Fluent EN, open worldwide.',
			image: '/editorial/international.jpg'
		}
	];

	const galleryRows = [
		[
			{ label: 'Shadow aesthetic', image: '/editorial/gallery-1.jpg' },
			{ label: 'Intimate mood', image: '/editorial/portfolio-2.jpg' },
			{ label: 'Red control', image: '/editorial/portfolio-3.jpg' }
		],
		[
			{ label: 'Night stare', image: '/editorial/gallery-4.jpg' },
			{ label: 'Dark elegance', image: '/editorial/gallery-5.jpg' },
			{ label: 'Morning light', image: '/editorial/gallery-6.jpg' }
		]
	];

	const stats = [
		{ value: '1.54m', label: 'Confident presence' },
		{ value: '85 / 67 / 92', label: 'Stunning curves' },
		{ value: 'EN', label: 'Fluent English' }
	];

</script>

<svelte:head>
	<title>Giorgia</title>
	<meta
		name="description"
		content="Giorgia model portfolio. Bold presence, elegant control, international energy, and a profile designed for premium connections."
	/>
</svelte:head>

<div class="page-shell">
	<header class="topbar">
		<div class="brand-mark">Giorgia</div>
		
		<nav class="topnav desktop-only">
			<a href="#portfolio">Portfolio</a>
			<a href="#approach">Approach</a>
		</nav>

		<button class="hamburger-btn mobile-only" aria-label="Toggle menu" on:click={toggleMenu}>
			<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
				<line x1="3" y1="12" x2="21" y2="12"></line>
				<line x1="3" y1="6" x2="21" y2="6"></line>
				<line x1="3" y1="18" x2="21" y2="18"></line>
			</svg>
		</button>
	</header>

	{#if isMenuOpen}
		<div class="mobile-menu-overlay">
			<button class="close-menu-btn" on:click={closeMenu} aria-label="Close menu">
				<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
					<line x1="18" y1="6" x2="6" y2="18"></line>
					<line x1="6" y1="6" x2="18" y2="18"></line>
				</svg>
			</button>
			<nav class="mobile-nav">
				<a href="#portfolio" on:click={closeMenu}>Portfolio</a>
				<a href="#approach" on:click={closeMenu}>Approach</a>
			</nav>
		</div>
	{/if}

	<section class="hero">
		<div class="hero-heading">
			<h1>Giorgia</h1>
		</div>

		<div class="hero-grid">
			{#each heroCards as card}
				<article class="hero-card">
					<div class="image-wrap">
						<img src={card.image} alt={card.title} />
					</div>
					<div class="card-meta">
						<p>{card.subtitle}</p>
						<h2>{card.title}</h2>
					</div>
				</article>
			{/each}
		</div>

		<div class="hero-editorial">
			<div class="hero-belief">
				<p class="section-label">About</p>
				<h2>
					Elegant. Driven. Unforgettable.
				</h2>
			</div>
			<div class="hero-notes">
				<div>
					<p class="note-kicker">Energy</p>
					<p>Bold, feminine, and direct.</p>
				</div>
				<div>
					<p class="note-kicker">Languages</p>
					<p>Fluent English. International mindset.</p>
				</div>
				<div>
					<p class="note-kicker">Availability</p>
					<p>Open to traveling worldwide.</p>
				</div>
			</div>
		</div>

		<div class="hero-story-grid">
			<article class="hero-story-card">
				<p class="section-label">Presence</p>
				<h3>Elegant & Assured</h3>
				<p>
					Natural control and confidence.
				</p>
				<a class="secondary-link editorial-link" href="#portfolio">See the mood</a>
			</article>
			<div class="hero-story-image">
				<img src="/editorial/story-1.jpg" alt="Editorial feature portrait" />
			</div>
			<div class="hero-story-notes">
				<article>
					<p class="note-kicker">Lifestyle</p>
					<h3>World Explorer</h3>
					<p>Loves discovering new cultures.</p>
				</article>
				<article>
					<p class="note-kicker">Connection</p>
					<h3>Mutual Respect</h3>
					<p>Energy and attitude alignment is key.</p>
				</article>
			</div>
		</div>
	</section>

	<section class="manifesto" id="approach">
		<div class="manifesto-copy">
			<p class="section-label">Profile</p>
			<h2>Magnetic feminine energy.</h2>
			<p>
				A blend of confidence and softness, polished and personal.
			</p>
		</div>

		<div class="manifesto-note">
			<div class="note-card">
				<p class="note-kicker">Measurements</p>
				<p>
					1.54m | 85-67-92. Striking and full of character.
				</p>
			</div>
			<div class="mini-portrait">
				<img src="/editorial/profile-1.jpg" alt="Mini editorial portrait" />
			</div>
		</div>
	</section>

	<section class="split-feature">
		<div class="feature-image">
			<img src="/editorial/profile-2.jpg" alt="Editorial portrait with motion" />
		</div>
		<div class="feature-copy">
			<p class="section-label">Character</p>
			<h2>She knows what she wants.</h2>
			<p>
				Quiet control, strong attitude, and clear energy.
			</p>
			<div class="stat-grid">
				{#each stats as stat}
					<div>
						<strong>{stat.value}</strong>
						<span>{stat.label}</span>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<section class="services">
		<div class="section-heading">
			<p class="section-label">Highlights</p>
			<h2>The details that define her.</h2>
		</div>
		<div class="services-grid">
			{#each featureCards as card}
				<article>
					<div class="service-image">
						<img src={card.image} alt={card.title} />
					</div>
					<h3>{card.title}</h3>
					<p>{card.copy}</p>
				</article>
			{/each}
		</div>
	</section>

	<section class="banner">
		<div class="banner-panel">
			<p class="section-label">Signature vibe</p>
			<h2>Energy.<br />Attitude.<br />Respect.</h2>
		</div>
		<div class="banner-copy">
			<p>
				Open to connections. Bold, elegant, and impossible to ignore.
			</p>
		</div>
	</section>

	<section class="gallery" id="portfolio">
		<div class="section-heading compact">
			<p class="section-label">Portfolio</p>
			<h2>Selected moods and moments.</h2>
		</div>
		{#each galleryRows as row}
			<div class="gallery-row">
				{#each row as item}
					<figure>
						<img src={item.image} alt={item.label} />
						<figcaption>{item.label}</figcaption>
					</figure>
				{/each}
			</div>
		{/each}
	</section>

	<footer class="elegant-footer">
		<div class="footer-primary">
			<h2 class="footer-logo">Giorgia</h2>
			<div class="footer-contact">
				<a href="mailto:hello@giorgia.com" class="footer-link" aria-label="Email">
					<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
						<path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path>
						<polyline points="22,6 12,13 2,6"></polyline>
					</svg>
				</a>
				<a href="https://instagram.com/" target="_blank" rel="noopener noreferrer" class="footer-link" aria-label="Instagram">
					<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
						<rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect>
						<path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path>
						<line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line>
					</svg>
				</a>
			</div>
		</div>
		<div class="footer-secondary">
			<p>© {new Date().getFullYear()} Giorgia. All rights reserved.</p>
			<div class="footer-nav">
				<a href="#portfolio">Portfolio</a>
				<a href="#approach">Approach</a>
			</div>
		</div>
	</footer>
</div>

<style>
	.page-shell {
		width: 100%;
		margin: 0 auto;
		padding: 0 0 2rem;
	}

	.topbar,
	.manifesto,
	.split-feature,
	.banner,
	.cta,
	.footer {
		backdrop-filter: blur(18px);
	}

	.topbar {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 1rem 2rem 1.1rem;
		border-bottom: 1px solid var(--line);
		background: transparent;
	}

	.mobile-only {
		display: none;
	}

	.hamburger-btn, .close-menu-btn {
		background: transparent;
		border: none;
		color: var(--text);
		cursor: pointer;
		padding: 0.5rem;
		display: none;
		align-items: center;
		justify-content: center;
	}

	.mobile-menu-overlay {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(5, 5, 5, 0.98);
		backdrop-filter: blur(12px);
		z-index: 1000;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
	}

	.close-menu-btn {
		position: absolute;
		top: 1.5rem;
		right: 1.5rem;
		display: flex;
	}

	.mobile-nav {
		display: flex;
		flex-direction: column;
		gap: 2.5rem;
		text-align: center;
	}

	.mobile-nav a {
		font-family: var(--heading-font);
		font-size: 2.5rem;
		color: var(--text);
		text-transform: uppercase;
		letter-spacing: 0.1em;
	}

	.brand-mark,
	.topnav {
		display: flex;
		align-items: center;
		gap: 1rem;
	}

	.brand-mark {
		font-size: 0.68rem;
		letter-spacing: 0.22em;
		text-transform: uppercase;
	}

	.topnav a,
	.section-label,
	.card-meta p,
	figcaption,
	.note-kicker,
	.footer span,
	.hero-meta-row,
	.hero-rule-row {
		font-size: 0.72rem;
		letter-spacing: 0.16em;
		text-transform: uppercase;
		color: var(--muted);
	}

	.manifesto,
	.split-feature,
	.banner,
	.cta,
	.services,
	.gallery,
	.testimonials,
	.footer {
		border-top: 1px solid var(--line);
		background: transparent;
		box-shadow: none;
	}

	.hero {
		padding: 1rem 2rem 2rem;
		background: transparent;
	}

	.hero-heading h1,
	.manifesto-copy h2,
	.feature-copy h2,
	.section-heading h2,
	.banner-panel h2,
	.cta-copy h2 {
		font-family: var(--heading-font);
		font-weight: 400;
		line-height: 0.9;
		letter-spacing: -0.04em;
		margin: 0;
	}

	.hero-heading {
		padding-bottom: 0.85rem;
		border-bottom: 1px solid var(--line);
	}

	.hero-meta-row,
	.hero-rule-row,
	.hero-notes,
	.hero-story-grid {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 0.9rem;
	}

	.hero-meta-row p,
	.hero-rule-row p {
		margin: 0;
	}

	.hero-meta-row a {
		justify-self: end;
		font-size: 0.72rem;
		letter-spacing: 0.16em;
		text-transform: uppercase;
	}

	.hero-heading h1 {
		font-family: var(--heading-font);
		font-size: clamp(2.8rem, 8vw, 5.5rem);
		font-weight: 700;
		line-height: 0.88;
		letter-spacing: 0.05em;
		text-transform: uppercase;
		margin: 0.65rem 0 0.5rem;
		color: #f7f1e7;
	}

	.hero-grid {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 0.55rem;
		padding-top: 0.7rem;
	}

	.hero-card,
	.services article,
	.testimonial-grid article {
		animation: float-in 900ms ease both;
	}

	.hero-card:nth-child(2),
	.services article:nth-child(2),
	.testimonial-grid article:nth-child(2) {
		animation-delay: 120ms;
	}

	.hero-card:nth-child(3),
	.services article:nth-child(3) {
		animation-delay: 240ms;
	}

	.hero-card {
		display: flex;
		flex-direction: column;
		gap: 0.45rem;
	}

	.image-wrap,
	.feature-image,
	.service-image,
	.gallery figure,
	.mini-portrait,
	.hero-story-image {
		position: relative;
		overflow: hidden;
	}

	.image-wrap img,
	.feature-image img,
	.service-image img,
	.gallery figure img,
	.mini-portrait img,
	.hero-story-image img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		transform: scale(1.01);
		transition: transform 600ms ease;
	}

	.hero-card:hover img,
	.feature-image:hover img,
	.service-image:hover img,
	.gallery figure:hover img,
	.mini-portrait:hover img,
	.hero-story-image:hover img {
		transform: scale(1.06);
	}

	.image-wrap {
		aspect-ratio: 3 / 4;
		height: auto;
	}

	.card-meta {
		padding: 0;
	}

	.card-meta h2 {
		font-family: "Arial", "Helvetica Neue", sans-serif;
		font-size: 1.55rem;
		font-weight: 500;
		margin: 0.15rem 0 0;
		color: #f3ede3;
	}

	.hero-editorial {
		display: grid;
		grid-template-columns: 1.2fr 1fr;
		gap: 1.2rem;
		padding: 1.4rem 0;
		border-bottom: 1px solid var(--line);
	}

	.hero-belief h2,
	.hero-story-card h3,
	.hero-story-notes h3,
	.services h3,
	.cta-card h3 {
		font-family: var(--heading-font);
		font-weight: 400;
		letter-spacing: -0.04em;
		margin: 0.35rem 0 0;
	}

	.hero-belief h2 {
		font-size: clamp(1.6rem, 3.5vw, 2.5rem);
		line-height: 1.04;
		max-width: 34rem;
	}

	.hero-notes {
		align-items: start;
	}

	.hero-notes div,
	.hero-story-notes article {
		padding-top: 0.25rem;
		border-top: 1px solid var(--line);
	}

	.hero-notes div p:last-child,
	.hero-story-card p,
	.hero-story-notes p:last-child {
		margin: 0.35rem 0 0;
		font-size: 0.92rem;
		line-height: 1.6;
		color: var(--muted);
	}

	.hero-story-grid {
		align-items: start;
		padding-top: 1rem;
	}

	.hero-story-card h3 {
		font-size: clamp(1.5rem, 2.5vw, 2.2rem);
		line-height: 0.96;
		max-width: 16rem;
	}

	.hero-story-image {
		aspect-ratio: 4 / 5;
		height: auto;
		border: 1px solid rgba(246, 241, 232, 0.1);
	}

	.hero-story-notes {
		display: grid;
		gap: 1rem;
	}

	.editorial-link {
		margin-top: 1rem;
		display: inline-flex;
		align-items: center;
		padding: 0;
		border: 0;
		background: transparent;
		font-size: 0.8rem;
		letter-spacing: 0.12em;
		text-transform: uppercase;
	}

	.manifesto-copy p:last-child,
	.feature-copy p,
	.banner-copy p,
	.cta-copy p {
		max-width: 34rem;
		font-size: 1.05rem;
		line-height: 1.75;
		color: var(--muted);
	}

	.primary-link,
	.secondary-link {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		padding: 0.95rem 1.4rem;
		border-radius: 999px;
		transition:
			transform 220ms ease,
			background-color 220ms ease,
			color 220ms ease,
			border-color 220ms ease,
			box-shadow 220ms ease;
	}

	.primary-link {
		background: var(--text);
		color: #fff8f2;
		box-shadow: 0 16px 32px rgba(19, 19, 19, 0.18);
	}

	.primary-link.dark {
		background: #fff7ef;
		color: var(--text);
	}

	.secondary-link {
		border: 1px solid var(--line);
		background: rgba(255, 255, 255, 0.65);
	}

	.primary-link:hover,
	.secondary-link:hover,
	.topnav a:hover,
	.footer-links a:hover,
	.editorial-link:hover {
		transform: translateY(-2px);
	}

	.manifesto,
	.split-feature,
	.cta {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 2rem;
		padding: 2rem;
		margin-top: 0;
	}

	.manifesto-copy h2,
	.feature-copy h2,
	.section-heading h2,
	.banner-panel h2,
	.cta-copy h2 {
		font-size: clamp(1.8rem, 4vw, 3.2rem);
		margin-top: 0.4rem;
	}

	.manifesto-note {
		display: grid;
		grid-template-columns: 1fr 0.9fr;
		gap: 1rem;
		align-items: end;
	}

	.note-card {
		padding: 1.4rem;
		border-radius: 0;
		background: linear-gradient(180deg, rgba(217, 135, 103, 0.18), rgba(21, 21, 21, 0.92));
		border: 1px solid rgba(246, 241, 232, 0.08);
	}

	.note-card p:last-child,
	.footer-brand {
		margin: 0;
		font-size: 1rem;
		line-height: 1.7;
	}

	.mini-portrait {
		aspect-ratio: 3 / 4;
		height: auto;
		border: 1px solid rgba(246, 241, 232, 0.08);
	}

	.feature-image {
		min-height: 38rem;
		border: 1px solid rgba(246, 241, 232, 0.08);
	}

	.feature-copy {
		display: flex;
		flex-direction: column;
		justify-content: center;
	}

	.stat-grid {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 1rem;
		margin-top: 2rem;
	}

	.stat-grid div {
		padding-top: 1rem;
		border-top: 1px solid var(--line);
	}

	.stat-grid strong {
		display: block;
		font-family: var(--heading-font);
		font-size: 1.4rem;
		font-weight: 400;
		margin-bottom: 0.35rem;
	}

	.stat-grid span {
		display: block;
		color: var(--muted);
		line-height: 1.6;
	}

	.services,
	.gallery,
	.testimonials {
		margin-top: 0;
		padding: 2rem;
	}

	.section-heading {
		display: flex;
		align-items: end;
		justify-content: space-between;
		gap: 1rem;
		margin-bottom: 1.1rem;
	}

	.section-heading.compact {
		margin-bottom: 1rem;
	}

	.services-grid,
	.testimonial-grid {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 1rem;
	}

	.services article,
	.testimonial-grid article {
		padding: 0;
		border-radius: 0;
		background: transparent;
		border: 0;
		box-shadow: none;
	}

	.service-image {
		aspect-ratio: 3 / 4;
		height: auto;
		border: 1px solid rgba(246, 241, 232, 0.08);
		margin-bottom: 1rem;
	}

	.services h3,
	.cta-card h3 {
		font-size: 1.75rem;
	}

	.services article p,
	.quote,
	.author + span {
		color: var(--muted);
		line-height: 1.7;
	}

	.banner {
		display: grid;
		grid-template-columns: 1fr 0.95fr;
		gap: 2rem;
		padding: 2rem;
		background: #000000;
		color: #f8f3ea;
	}

	.banner .section-label,
	.banner-copy p {
		color: rgba(248, 255, 249, 0.84);
	}

	.banner-panel h2 {
		font-size: clamp(3rem, 7vw, 6rem);
	}

	.gallery-row {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 1rem;
		margin-bottom: 1rem;
	}

	.gallery figure {
		margin: 0;
		border: 1px solid var(--line);
		background: linear-gradient(180deg, rgba(17, 17, 17, 0.96), rgba(10, 10, 10, 0.94));
		box-shadow: none;
	}

	.gallery figure img {
		aspect-ratio: 4 / 4.6;
	}

	figcaption {
		padding: 0.9rem 1rem 1rem;
	}

	.quote {
		font-size: 1.05rem;
		margin: 0 0 1.5rem;
	}

	.author {
		margin: 0;
		font-family: var(--heading-font);
		font-size: 1.4rem;
	}

	.cta-card {
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		padding: 1.5rem;
		border-radius: 0;
		background: linear-gradient(180deg, rgba(247, 241, 231, 0.96), rgba(225, 214, 201, 0.92));
		color: #111111;
		min-height: 16rem;
	}

	.elegant-footer {
		padding: 6rem 2rem 2rem;
		border-top: 1px solid var(--line);
		display: flex;
		flex-direction: column;
		gap: 3.5rem;
	}

	.footer-primary {
		display: flex;
		justify-content: space-between;
		align-items: flex-start;
	}

	.footer-logo {
		font-family: var(--heading-font);
		font-size: clamp(3rem, 6vw, 4.5rem);
		line-height: 1;
		font-weight: 400;
		color: #f7f1e7;
		margin: 0;
	}

	.footer-contact {
		display: flex;
		flex-direction: row;
		align-items: center;
		gap: 1.25rem;
		padding-top: 0.5rem;
	}

	.footer-contact a {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		color: #f7f1e7;
		transition: opacity 200ms ease;
		text-decoration: none;
	}

	.footer-contact a:hover {
		opacity: 0.6;
	}

	.footer-secondary {
		display: flex;
		justify-content: space-between;
		align-items: flex-end;
		padding-top: 2rem;
		border-top: 1px solid rgba(246, 241, 232, 0.08);
	}

	.footer-secondary p {
		margin: 0;
		font-size: 0.72rem;
		letter-spacing: 0.16em;
		text-transform: uppercase;
		color: var(--muted);
	}

	.footer-nav {
		display: flex;
		gap: 2rem;
	}

	.footer-nav a {
		font-size: 0.72rem;
		letter-spacing: 0.16em;
		text-transform: uppercase;
		color: var(--muted);
		transition: color 200ms ease;
		text-decoration: none;
	}

	.footer-nav a:hover {
		color: #f7f1e7;
	}

	@media (max-width: 820px) {
		.elegant-footer {
			padding: 4rem 1.35rem 1.35rem;
			gap: 3rem;
		}
		
		.footer-primary {
			flex-direction: column;
			gap: 2rem;
		}
		
		.footer-contact {
			align-items: flex-start;
			padding-top: 0;
		}
		
		.footer-secondary {
			flex-direction: column;
			align-items: flex-start;
			gap: 1.5rem;
		}
	}

	.hero-story-card h3,
	.hero-story-notes h3,
	.hero-belief h2,
	.manifesto-copy h2,
	.feature-copy h2,
	.section-heading h2,
	.cta-copy h2,
	.author,
	.footer-brand {
		color: #f7f1e7;
	}

	.primary-link {
		background: #f6f1e8;
		color: #111111;
		box-shadow: 0 16px 32px rgba(0, 0, 0, 0.32);
	}

	.primary-link.dark {
		background: #111111;
		color: #f6f1e8;
	}

	.secondary-link {
		border: 1px solid rgba(246, 241, 232, 0.16);
		background: rgba(255, 255, 255, 0.03);
		color: #f1eadf;
	}

	@keyframes float-in {
		from {
			opacity: 0;
			transform: translateY(24px);
		}

		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@media (max-width: 1080px) {
		.manifesto,
		.split-feature,
		.banner,
		.cta,
		.hero-editorial {
			grid-template-columns: 1fr;
		}

		.hero-grid,
		.hero-story-grid,
		.services-grid,
		.testimonial-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.hero-notes {
			grid-template-columns: 1fr;
		}

		.feature-image {
			min-height: 22rem;
		}
	}

	@media (max-width: 820px) {
		.desktop-only {
			display: none !important;
		}

		.mobile-only, .hamburger-btn, .close-menu-btn {
			display: flex !important;
		}

		.page-shell {
			width: 100%;
			padding-top: 0;
		}

		.topbar {
			padding: 1rem 1.35rem 1.1rem;
			align-items: center;
			flex-direction: row;
			justify-content: space-between;
			gap: 0;
		}

		.topnav {
			flex-wrap: wrap;
			gap: 0.75rem;
		}

		.manifesto,
		.split-feature,
		.banner,
		.cta,
		.services,
		.gallery,
		.testimonials,
		.footer,
		.hero {
			padding: 1.35rem;
		}

		.hero-meta-row,
		.hero-rule-row,
		.hero-grid,
		.hero-story-grid,
		.services-grid,
		.testimonial-grid,
		.gallery-row,
		.stat-grid,
		.manifesto-note {
			grid-template-columns: 1fr;
		}

		.image-wrap,
		.hero-story-image {
			height: auto;
		}

		.feature-image {
			min-height: 18rem;
		}

		.section-heading,
		.footer {
			flex-direction: column;
			align-items: flex-start;
		}

		.hero-meta-row a {
			justify-self: start;
		}
	}

	@media (max-width: 560px) {
		.hero-heading h1 {
			font-size: clamp(3rem, 16vw, 4.7rem);
		}

		.hero-belief h2,
		.hero-story-card h3,
		.manifesto-copy h2,
		.feature-copy h2,
		.section-heading h2,
		.banner-panel h2,
		.cta-copy h2 {
			line-height: 1;
		}

		.manifesto-copy p:last-child,
		.feature-copy p,
		.banner-copy p,
		.cta-copy p,
		.services article p,
		.quote,
		.hero-notes div p:last-child,
		.hero-story-card p,
		.hero-story-notes p:last-child {
			font-size: 0.97rem;
			line-height: 1.65;
		}

		.primary-link,
		.secondary-link {
			width: 100%;
		}
	}
</style>
