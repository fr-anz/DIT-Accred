<script lang="ts">
	import {
		Award,
		BookOpen,
		CodeXml,
		FlaskConical,
		Presentation,
		BadgeCheck,
		Landmark,
		Plus
	} from '@lucide/svelte';
	import AchievementPhotoViewer from '#lib/components/AchievementPhotoViewer.svelte';
	import praiseRachelNayre from '#lib/assets/faculty/praise-2026-rachel-nayre.jpg';
	import praiseJohnDustinSantos from '#lib/assets/faculty/praise-2026-john-dustin-santos.jpg';

	const facultyDevAreas = [
		{
			title: 'Instructional Competence',
			desc: 'Enhancing teaching strategies, assessment practices, outcomes-based education, and learner-centered approaches.',
			icon: BookOpen
		},
		{
			title: 'Technical & Professional Expertise',
			desc: 'Updating knowledge and skills in software development, cybersecurity, data analytics, networking, and information systems.',
			icon: CodeXml
		},
		{
			title: 'Research & Innovation',
			desc: 'Strengthening research capabilities, academic writing, publication, presentation, and participation in research initiatives.',
			icon: FlaskConical
		},
		{
			title: 'Instructional Materials Development',
			desc: 'Improving competencies in preparing, designing, evaluating, and utilizing technology-enhanced learning resources.',
			icon: Presentation
		},
		{
			title: 'Professional & Academic Development',
			desc: 'Encouraging participation in conferences, professional organizations, certification programs, and career advancement.',
			icon: BadgeCheck
		},
		{
			title: 'Leadership & Management',
			desc: 'Developing competencies in academic leadership, quality assurance, curriculum development, and institutional governance.',
			icon: Landmark
		}
	];

	const honorees = [
		{
			name: 'Rachel A. Nayre',
			poster: praiseRachelNayre,
			achievement:
				'Led the first-semester ITEES rankings with 95.8013 and earned 95.0894 in the second semester.'
		},
		{
			name: 'John Dustin D. Santos',
			poster: praiseJohnDustinSantos,
			achievement:
				'Earned the ISC2 cybersecurity certification and placed second in the second-semester ITEES rankings with 96.4574.'
		}
	];
	const awardPhotos = honorees.map(({ name, poster, achievement }) => ({
		src: poster,
		alt: `2026 PUP PRAISE Outstanding Faculty award poster for ${name}`,
		caption: `${name}, 2026 PUP PRAISE Outstanding Faculty. ${achievement}`
	}));
	let selectedPhotoIndex = $state<number | null>(null);
	const semesters = ['1st', '2nd'] as const;
	let semester = $state<(typeof semesters)[number]>('1st');
	const rankings = {
		'1st': [
			{ rank: 1, name: 'Rachel A. Nayre', score: '95.8013' },
			{ rank: 2, name: 'Yuzef Ezeckiel D. Esparrago', score: '95.5209' },
			{ rank: 3, name: 'John Dustin D. Santos', score: '95.1772' },
			{ rank: 4, name: 'Antonio T. Luna', score: '93.3918' }
		],
		'2nd': [
			{ rank: 1, name: 'Antonio T. Luna', score: '97.2650' },
			{ rank: 2, name: 'John Dustin D. Santos', score: '96.4574' },
			{ rank: 3, name: 'Yuzef Ezeckiel D. Esparrago', score: '95.6444' },
			{ rank: 4, name: 'Rachel A. Nayre', score: '95.0894' },
			{ rank: 5, name: 'Kevin Paul P. Untalan', score: '93.7276' },
			{ rank: 6, name: 'Sancho Glen G. Lastimosa', score: '92.9773' },
			{ rank: 7, name: 'Maria Leonila C. Amata', score: '92.6387' },
			{ rank: 8, name: 'Rosita E. Canlas', score: '92.4237' },
			{ rank: 9, name: 'Erico DR. Arcinas', score: '90.5990' }
		]
	};
</script>

<section class="content_section faculty" id="faculty-achievements" aria-labelledby="faculty-title">
	<div class="section_label">
		<Award size={26} strokeWidth={1.5} class="section_icon maroon" aria-hidden="true" />
		<h2 class="t_eyebrow" id="faculty-title">FACULTY ACHIEVEMENTS &amp; CPD</h2>
	</div>
	<hr class="section_divider" />

	<section class="awards" aria-labelledby="awards-title">
		<header class="awards-intro">
			<h3 id="awards-title">PUP PRAISE <br />Awards <span>2026</span></h3>
			<p>Outstanding faculty from the Department of Information Technology, CCIS.</p>
		</header>
		{#each honorees as person, index (person.name)}
			<figure>
				<button
					class="poster"
					type="button"
					aria-haspopup="dialog"
					onclick={() => (selectedPhotoIndex = index)}
					aria-label={`View full-size award poster for ${person.name}`}
				>
					<img
						src={person.poster}
						width="1890"
						height="1890"
						alt={`PUP PRAISE Outstanding Faculty award poster for ${person.name}`}
						loading="lazy"
						decoding="async"
					/>
				</button>
				<figcaption>
					<h4 class="t_card_name">{person.name}</h4>
					<p>{person.achievement}</p>
				</figcaption>
			</figure>
		{/each}
	</section>

	<div class="development">
		<section aria-labelledby="development-title">
			<h3 class="t_card_title" id="development-title">Continuing professional development</h3>
			<div class="areas">
				{#each facultyDevAreas as area, i (area.title)}
					<details open={i === 0}>
						<summary>
							<area.icon size={22} strokeWidth={1.7} aria-hidden="true" />
							{area.title}
							<Plus class="expand" size={19} aria-hidden="true" />
						</summary>
						<p>{area.desc}</p>
					</details>
				{/each}
			</div>
		</section>
		<section class="credentials" aria-labelledby="credentials-title">
			<h3 class="t_card_title" id="credentials-title">Faculty credentials</h3>
			<article>
				<h4>Leadership and Management Program (LAMP) Plaque</h4>
				<p class="recipient">Dr. Benilda Eleonor V. Comendador</p>
				<p>
					Academic leadership, governance, strategic planning, quality assurance, and succession
					readiness.
				</p>
			</article>
			<article>
				<h4>ISC2 Certified in Cybersecurity (CC)</h4>
				<p class="recipient">Mr. John Dustin D. Santos</p>
				<p>Applied across coursework, labs, research, and mentoring.</p>
			</article>
		</section>
	</div>

	<section class="evaluations" aria-labelledby="feedback-title">
		<div>
			<h3 class="t_card_title" id="feedback-title">Learner satisfaction</h3>
			<p>
				Each semester, the program chair and academic administrators review ITEES evaluations to
				guide teaching and faculty development.
			</p>
			<p>
				Course evaluations and program surveys assess curriculum structure, workload, learning
				resources, and labs. Exit surveys, tracer studies, and OJT supervisor evaluations assess
				graduate readiness and workplace performance.
			</p>
		</div>
		<div class="results">
			<h4 class="t_card_title">ITEES outstanding faculty</h4>
			<p class="academic-year">Academic year 2025–2026</p>
			<div class="semesters" role="group" aria-label="ITEES semester">
				{#each semesters as term (term)}
					<button
						type="button"
						aria-pressed={semester === term}
						aria-controls="faculty-rankings"
						onclick={() => (semester = term)}
					>
						{term} semester
					</button>
				{/each}
			</div>
			<table id="faculty-rankings">
				<caption class="sr-only">Outstanding faculty, {semester} semester, AY 2025–2026</caption>
				<thead>
					<tr>
						<th scope="col">Rank</th><th scope="col">Faculty member</th><th scope="col">Score</th>
					</tr>
				</thead>
				<tbody>
					{#each rankings[semester] as entry (entry.name)}
						<tr><td>{entry.rank}</td><th scope="row">{entry.name}</th><td>{entry.score}</td></tr>
					{/each}
				</tbody>
			</table>
		</div>
	</section>
</section>

<AchievementPhotoViewer photos={awardPhotos} bind:selectedPhotoIndex />

<style>
	.faculty {
		--paper: color-mix(in srgb, var(--c-gold) 9%, var(--c-surface));
		--muted: color-mix(in srgb, var(--c-ink) 76%, var(--c-surface));
		--space: clamp(36px, 4.4vw, 80px);
		letter-spacing: normal;
	}
	.faculty p {
		font: 400 clamp(0.95rem, 1vw, 1.125rem)/1.6 var(--font-body);
		letter-spacing: normal;
	}
	.awards {
		position: relative;
		isolation: isolate;
		overflow: hidden;
		display: grid;
		grid-template-columns: minmax(0, 0.88fr) repeat(2, minmax(0, 1fr));
		gap: clamp(20px, 2.8vw, 52px);
		padding: clamp(24px, 3.4vw, 64px);
		border-radius: 25px;
		color: var(--c-surface);
		background: var(--panel-maroon);
	}
	.awards::before {
		content: '';
		position: absolute;
		inset: 0;
		z-index: -1;
		background: repeating-radial-gradient(
			circle at -12% 120%,
			transparent 0 19px,
			color-mix(in srgb, var(--c-gold) 15%, transparent) 20px,
			transparent 21px 36px
		);
		mask-image: linear-gradient(90deg, black, transparent 44%);
	}
	.awards-intro {
		align-self: center;
	}
	.awards-intro h3 {
		margin: 0;
		font: 700 clamp(2rem, 3.3vw, 4rem)/1.05 var(--font-heading);
		letter-spacing: -0.045em;
	}
	.awards-intro h3 span {
		display: block;
		margin-block: 0.08em 0.2em;
		color: var(--c-gold-light);
		font-size: 1.7em;
		font-weight: 400;
		letter-spacing: -0.065em;
	}
	.awards-intro p {
		max-width: 28ch;
	}
	.awards figure {
		margin: 0;
	}
	.poster {
		display: block;
		width: 100%;
		border: 0;
		cursor: zoom-in;
		padding: clamp(5px, 0.5vw, 9px);
		background: var(--c-surface);
		border-radius: 3px;
	}
	.poster img {
		display: block;
		width: 100%;
		height: auto;
		outline: 1px solid oklch(0 0 0 / 0.1);
		outline-offset: -1px;
	}
	figcaption {
		padding-block-start: 1.25rem;
	}
	figcaption h4 {
		margin: 0;
		font-size: clamp(1.35rem, 1.95vw, 2.2rem);
		color: var(--c-surface);
		letter-spacing: -0.025em;
	}
	figcaption p {
		margin: 0.45rem 0 0;
		color: color-mix(in srgb, var(--c-surface) 86%, var(--c-shell));
	}
	.development,
	.evaluations {
		display: grid;
		grid-template-columns: minmax(0, 1.3fr) minmax(0, 1fr);
		gap: var(--space);
		margin-top: var(--space);
		align-items: start;
	}
	.faculty .t_card_title {
		margin: 0;
		color: var(--c-maroon-deep);
		font-size: clamp(1.55rem, 2.2vw, 2.6rem);
		letter-spacing: -0.035em;
		text-wrap: balance;
	}
	.areas {
		margin-top: 1.35rem;
	}
	details {
		border-bottom: 1px solid var(--c-shell);
	}
	details:first-child {
		border-top: 1px solid var(--c-shell);
	}
	summary {
		display: grid;
		grid-template-columns: 22px 1fr 19px;
		align-items: center;
		gap: 0.9rem;
		padding: 1rem 0.25rem;
		min-height: 52px;
		font: 600 clamp(1rem, 1.2vw, 1.35rem)/1.3 var(--font-heading);
		cursor: pointer;
	}
	summary::-webkit-details-marker {
		display: none;
	}
	summary :global(svg),
	details[open] summary {
		color: var(--c-maroon);
	}
	details[open] :global(.expand path:last-child) {
		visibility: hidden;
	}
	details p {
		margin: -0.35rem 1.8rem 1.2rem 2.55rem;
		color: var(--muted);
	}
	.credentials {
		padding: clamp(22px, 2.6vw, 48px);
		border-radius: 25px;
		background: var(--paper);
	}
	.credentials article {
		border-top: 1px solid color-mix(in srgb, var(--c-gold) 45%, var(--c-shell));
		margin-top: 1.3rem;
		padding-top: 1.3rem;
	}
	.credentials h4 {
		margin: 0;
		font: 700 clamp(1.15rem, 1.45vw, 1.65rem)/1.2 var(--font-heading);
	}
	.credentials p {
		margin: 0.5rem 0 0;
	}
	.credentials .recipient {
		color: var(--c-maroon);
		font-weight: 600;
	}
	.evaluations {
		grid-template-columns: minmax(0, 0.8fr) minmax(0, 1.2fr);
		border-top: 1px solid var(--c-shell);
		padding-top: var(--space);
	}
	.evaluations p {
		margin: 1rem 0 0;
		max-width: 58ch;
		color: var(--muted);
	}
	.results .academic-year {
		margin-top: 0.25rem;
	}
	.semesters {
		display: flex;
		gap: 4px;
		width: fit-content;
		padding: 4px;
		margin-block: 1.1rem;
		border-radius: 999px;
		background: var(--c-shell);
	}
	.semesters button {
		border: 1px solid transparent;
		border-radius: 999px;
		padding: 0.5rem 1rem;
		min-height: 44px;
		background: transparent;
		color: var(--c-ink);
		font: 600 0.95rem/1.2 var(--font-heading);
		cursor: pointer;
	}
	.semesters button[aria-pressed='true'] {
		background: var(--c-maroon);
		color: var(--c-surface);
	}
	@media (hover: hover) {
		summary:hover,
		.semesters button[aria-pressed='false']:hover {
			color: var(--c-maroon);
			background: var(--paper);
		}
		.poster:hover {
			background: var(--c-gold-light);
		}
	}
	.faculty :is(summary, button):focus-visible {
		outline: 3px solid var(--c-gold-dark);
		outline-offset: 3px;
	}
	table {
		width: 100%;
		border-collapse: collapse;
		font-size: clamp(0.875rem, 1.1vw, 1.2rem);
	}
	th,
	td {
		padding: 0.75rem 0.5rem;
		text-align: start;
		border-bottom: 1px solid var(--c-shell);
	}
	thead th {
		border-bottom-color: var(--c-gold);
		color: var(--muted);
		font-weight: 500;
	}
	tbody th {
		font-weight: 600;
	}
	td {
		font-variant-numeric: tabular-nums;
	}
	th:first-child,
	td:first-child {
		padding-inline-start: 0;
	}
	th:last-child,
	td:last-child {
		text-align: end;
		padding-inline-end: 0;
	}
	td:last-child {
		color: var(--c-maroon);
		font-weight: 650;
	}
	@media (max-width: 960px) {
		.awards {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
		.awards-intro {
			grid-column: 1 / -1;
			display: flex;
			align-items: end;
			justify-content: space-between;
			gap: 1rem;
		}
		.awards-intro h3 br {
			display: none;
		}
		.awards-intro h3 span {
			display: inline;
			font-size: 1em;
		}
		.awards-intro p {
			margin: 0;
		}
	}
	@media (max-width: 760px) {
		.development,
		.evaluations {
			grid-template-columns: 1fr;
			gap: 2rem;
		}
		.awards-intro {
			display: block;
		}
		.awards-intro p {
			margin-top: 0.5rem;
			max-width: 100%;
		}
	}
	@media (max-width: 560px) {
		.awards {
			grid-template-columns: 1fr;
			gap: 1.8rem;
		}
	}
</style>
