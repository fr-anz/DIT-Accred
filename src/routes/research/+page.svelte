<script>
	import {
		ArrowUpRight,
		BookOpen,
		ChevronLeft,
		ChevronRight,
		Compass,
		KeyRound,
		Layers,
		Network,
		ShieldCheck,
		Trophy
	} from '@lucide/svelte';
	import { tick, untrack } from 'svelte';
	import { countUp, reveal } from '#lib/actions/motion.ts';
	import Footer from '#lib/components/footer.svelte';
	import { facultyResearch, facultyResearchByYear } from '#lib/data/facultyResearch.ts';
	import { narrativeReports } from '#lib/data/reportLinks.ts';

	const researchReport = narrativeReports.find(({ section }) => section === '/research');

	const prefersReducedMotion = () =>
		typeof window !== 'undefined' && window.matchMedia('(prefers-reduced-motion: reduce)').matches;

	const frameworkPillars = [
		{
			num: '01',
			title: 'Layered Administration',
			detail:
				'Dual oversight via OVPRED for macro resources and capacity building alongside the Department of IT for discipline-specific tracks.'
		},
		{
			num: '02',
			title: 'Inclusive Output Value',
			detail:
				'Recognizes peer-reviewed publications and practice-driven creative works, including deployable software and community systems.'
		},
		{
			num: '03',
			title: 'Domain Coverage',
			detail:
				'Maps research into information systems, data analytics, cybersecurity, software engineering, and educational technology.'
		}
	];

	const incentiveTracks = [
		{
			title: 'High-Impact Research Incentivization',
			detail:
				'Targets refereed dissemination in ACM, IEEE, and indexed proceedings while building co-authorship across senior and junior BSIT faculty.',
			photo: {
				src: '/internationalization/icfet-2026.webp',
				alt: 'A faculty member presenting research at ICFET 2026',
				caption: 'Faculty research presentation at ICFET 2026',
				width: 912,
				height: 409,
				fit: 'cover'
			}
		},
		{
			title: 'Undergraduate Competition Deployment',
			detail:
				'Advances student-led research to international fora and applied showcases—from WCSE 2025 in Jeju Island to WURI-ranked disaster systems.',
			photo: {
				src: '/internationalization/wcse-2025-jeju.webp',
				alt: 'PUP BSIT student presenters and their CCIS advisers at WCSE 2025',
				caption: 'BSIT presenters and CCIS advisers at WCSE 2025, Jeju Island',
				width: 723,
				height: 407,
				fit: 'cover'
			}
		},
		{
			title: 'Capstone Commercialization & Standardization',
			detail:
				'Moves capstones, action research, and institutional systems like OWBQMS into active classroom, agency, and community deployment.',
			photo: {
				src: '/internationalization/flood-alert-demo.webp',
				alt: 'FloodDetectWaze app showing a flood update near PUP Sta. Mesa',
				caption: 'FloodDetectWaze, a deployed community flood-alert system',
				width: 720,
				height: 1600,
				fit: 'contain'
			}
		},
		{
			title: 'Joint Global Research Linkages',
			detail:
				'Aligns CCIS tracks with PDP 2023–2028, DOST HNRDA 2022–2028, and CHED SDG-Based RDI priorities across international venues.',
			photo: {
				src: '/internationalization/ifloodsense-meeting.webp',
				alt: 'PUP and UMPSA researchers gathered on a video call',
				caption: 'IfloodSense joint research meeting with UMPSA',
				width: 1919,
				height: 860,
				fit: 'cover'
			}
		}
	];

	let activeTrack = $state(0);
	/* Continuous 0–1 scroll position through the pinned band. */
	let trackScroll = $state(0);
	const PIN_QUERY = '(min-height: 560px)';

	/**
	 * Pins the development-priorities band and steps through the tracks as the
	 * reader scrolls past it. Short viewports skip the pin and keep the tabs.
	 * @param {HTMLElement} node
	 */
	function trajectoryScroll(node) {
		const total = incentiveTracks.length;
		const media = window.matchMedia(PIN_QUERY);
		let frame = 0;
		const update = () => {
			frame = 0;
			if (!media.matches) return;
			const rect = node.getBoundingClientRect();
			const distance = rect.height - window.innerHeight;
			const progress = distance > 0 ? Math.min(1, Math.max(0, -rect.top / distance)) : 0;
			trackScroll = progress;
			activeTrack = Math.min(total - 1, Math.floor(progress * total));
		};
		const schedule = () => {
			if (!frame) frame = requestAnimationFrame(update);
		};
		update();
		window.addEventListener('scroll', schedule, { passive: true });
		window.addEventListener('resize', schedule);
		media.addEventListener('change', schedule);
		return {
			destroy() {
				cancelAnimationFrame(frame);
				window.removeEventListener('scroll', schedule);
				window.removeEventListener('resize', schedule);
				media.removeEventListener('change', schedule);
			}
		};
	}

	/** @param {number} index */
	function goToTrack(index) {
		activeTrack = index;
		const node = document.getElementById('trajectory');
		if (!node || !window.matchMedia(PIN_QUERY).matches) return;
		const distance = node.offsetHeight - window.innerHeight;
		const top =
			node.getBoundingClientRect().top +
			window.scrollY +
			distance * ((index + 0.5) / incentiveTracks.length);
		const lenis = /** @type {any} */ (window).lenis;
		if (lenis) lenis.scrollTo(top);
		else window.scrollTo({ top, behavior: prefersReducedMotion() ? 'auto' : 'smooth' });
	}

	/**
	 * @param {KeyboardEvent} event
	 * @param {number} index
	 */
	function onTrackKey(event, index) {
		const total = incentiveTracks.length;
		/** @type {Record<string, number>} */
		const moves = {
			ArrowRight: (index + 1) % total,
			ArrowDown: (index + 1) % total,
			ArrowLeft: (index - 1 + total) % total,
			ArrowUp: (index - 1 + total) % total,
			Home: 0,
			End: total - 1
		};
		const next = moves[event.key];
		if (next === undefined) return;
		event.preventDefault();
		goToTrack(next);
		document.getElementById(`track-tab-${next}`)?.focus({ preventScroll: true });
	}

	const agendaThemes = [
		{
			code: '01',
			area: 'Educational Technology and Innovation',
			pupTheme: 'Poverty Reduction, Peace and Security',
			scope:
				'Digital learning platforms, instructional systems, automated assessment, and academic integrity in teaching and learning.',
			frameworks: ['PDP 2023–2028', 'CHED SDG RDI'],
			sdgs: ['SDG 4', 'SDG 8']
		},
		{
			code: '02',
			area: 'Soft Infrastructure',
			pupTheme: 'Accelerating Infrastructure Development through S&T',
			scope:
				'Information systems, software architectures, databases, network services, and operational platforms.',
			frameworks: ['PDP 2023–2028', 'DOST HNRDA 2022–2028'],
			sdgs: ['SDG 9', 'SDG 11']
		},
		{
			code: '03',
			area: 'Business Processing and Outsourcing',
			pupTheme: 'Competitive Industry and Entrepreneurship',
			scope:
				'Workflow automation, decision support, data management, and enterprise productivity systems.',
			frameworks: ['PDP 2023–2028', 'DOST HNRDA 2022–2028'],
			sdgs: ['SDG 8', 'SDG 9']
		},
		{
			code: '04',
			area: 'Communication and Society',
			pupTheme: 'Social and Cultural Development',
			scope:
				'Digital communication, language technologies, human-computer interaction, and public information access.',
			frameworks: ['PDP 2023–2028', 'CHED SDG RDI'],
			sdgs: ['SDG 4', 'SDG 17']
		},
		{
			code: '05',
			area: 'Green Technology',
			pupTheme: 'Environmental Conservation, Protection & Rehabilitation',
			scope:
				'Environmental monitoring, resource efficiency, waste management, and climate-resilient computing.',
			frameworks: ['PDP 2023–2028', 'DOST HNRDA 2022–2028'],
			sdgs: ['SDG 11', 'SDG 12', 'SDG 13']
		}
	];

	const stakeholderStages = [
		'Review & approval',
		'Propose topics',
		'Conduct research',
		'National priorities',
		'Needs & partnerships'
	];

	const stakeholderRows = [
		{
			role: 'Administrators',
			active: [true, false, false, false, false]
		},
		{
			role: 'Faculty Members',
			active: [false, true, true, false, false]
		},
		{
			role: 'Students',
			active: [false, false, true, false, false]
		},
		{
			role: 'Gov’t Agencies (DOST, CHED, NEDA)',
			active: [false, false, false, true, false]
		},
		{
			role: 'Alumni, Parents & Industry',
			active: [false, true, false, false, true]
		}
	];

	const orderStages = [
		{ step: 'I', label: 'Protocol Submission' },
		{ step: 'II', label: 'Technical Evaluation' },
		{ step: 'III', label: 'Ethical Clearance' }
	];

	/* ── Scroll-linked pinned agenda stage ── */
	let agendaIndex = $state(0);
	const activeTheme = $derived(agendaThemes[agendaIndex]);
	let shownThemeCode = $state(Number(agendaThemes[0].code));

	function agendaChapters(node) {
		let frame = 0;
		const update = () => {
			frame = 0;
			const middle = window.innerHeight / 2;
			let idx = 0;
			[...node.children].forEach((chapter, i) => {
				if (chapter.getBoundingClientRect().top <= middle) idx = i;
			});
			agendaIndex = idx;
		};
		const schedule = () => {
			if (!frame) frame = requestAnimationFrame(update);
		};
		update();
		window.addEventListener('scroll', schedule, { passive: true });
		window.addEventListener('resize', schedule);
		return {
			destroy() {
				cancelAnimationFrame(frame);
				window.removeEventListener('scroll', schedule);
				window.removeEventListener('resize', schedule);
			}
		};
	}

	$effect(() => {
		const target = Number(activeTheme.code);
		const from = untrack(() => shownThemeCode);
		if (prefersReducedMotion() || from === target) {
			shownThemeCode = target;
			return;
		}
		const start = performance.now();
		let frame = requestAnimationFrame(function step(now) {
			const t = Math.min(1, (now - start) / 550);
			shownThemeCode = Math.round(from + (target - from) * (1 - Math.pow(1 - t, 3)));
			if (t < 1) frame = requestAnimationFrame(step);
		});
		return () => cancelAnimationFrame(frame);
	});

	function scrollToAgenda(code) {
		document.getElementById(`agenda-${code}`)?.scrollIntoView({
			behavior: prefersReducedMotion() ? 'instant' : 'smooth',
			block: 'center'
		});
	}

	const ongoingProjects = [
		{
			title:
				'The Evolution and Evaluation of Offline and Web-Based Quiz Management Systems: A Comprehensive Review and Quality Framework',
			area: 'EdTech & Innovation',
			quarter: 'Q4 2027',
			date: 'Dec 15, 2027',
			leads: 'Domingo, Mayor, Sagum, Santos, Violeta'
		},
		{
			title: 'Examination Management System with Test Data Bank and Test Administration Using LAN',
			area: 'EdTech & Innovation',
			quarter: 'Q2 2027',
			date: 'Jun 18, 2027',
			leads: 'Amata, Bedis Jr., Miclat, Usero'
		},
		{
			title:
				'Mitigating Academic Dishonesty in Offline Quiz Management Systems: An Evaluation of an Automated Violation Tracking System',
			area: 'EdTech & Innovation',
			quarter: 'Q2 2027',
			date: 'Apr 23, 2027',
			leads: 'Domingo, Santos'
		},
		{
			title: 'Automatic Essay Checker for Online Quiz Management System',
			area: 'EdTech & Innovation',
			quarter: 'Q2 2027',
			date: 'May 28, 2027',
			leads: 'Sagum'
		},
		{
			title:
				'A Resilient Hybrid Architecture for Automated Code Evaluation in Offline and Web-Based Quiz Management Systems',
			area: 'Soft Infrastructure',
			quarter: 'Q3 2027',
			date: 'Jul 10, 2027',
			leads: 'Mayor'
		},
		{
			title:
				'A Comprehensive Analysis of BERT, NAÏVE BAYES, and Support Vector Machine Algorithms for Document Classification System',
			area: 'Soft Infrastructure',
			quarter: 'Q3 2027',
			date: 'Aug 20, 2027',
			leads: 'Sagum'
		},
		{
			title:
				'Leadership and Quality Culture in the Wake of QMS: A Case Study of the Polytechnic University of the Philippines',
			area: 'BPO & Systems',
			quarter: 'Q1 2027',
			date: 'Mar 26, 2027',
			leads: 'Reyes'
		},
		{
			title:
				'QMS and the Stakeholder Experience: Assessing Satisfaction, Engagement, and Empowerment at the Polytechnic University of the Philippines',
			area: 'BPO & Systems',
			quarter: 'Q4 2027',
			date: 'Oct 15, 2027',
			leads: 'Sagum'
		}
	];

	const areaBreakdown = [
		{ name: 'Educational Technology & Innovation', count: 4, share: 100, peak: true },
		{ name: 'Soft Infrastructure', count: 2, share: 50, peak: false },
		{ name: 'Business Processing & Outsourcing', count: 2, share: 50, peak: false },
		{ name: 'Communication & Society', count: 0, share: 0, peak: false },
		{ name: 'Green Technology', count: 0, share: 0, peak: false }
	];

	const q2027Breakdown = [
		{ q: 'Q1', count: 1, height: 33 },
		{ q: 'Q2', count: 3, height: 100 },
		{ q: 'Q3', count: 2, height: 67 },
		{ q: 'Q4', count: 2, height: 67 }
	];

	const recognitionHighlights = [
		{
			metric: '#65',
			title: 'RESBAC & FLOODDETECTWAZE (I-DRIM)',
			note: 'WURI 2025 global ranking · Cooperative & disaster resilience',
			detail:
				'Ranked 65th globally in Research Representative Project—pairing BSIT’s RESBAC and BSCS’s FloodDetectWaze with cooperative e-commerce and Palayan crop-loss forecasting.'
		},
		{
			metric: '2025',
			title: 'OWBQMS PHASE 2 DEPLOYMENT',
			note: 'Classroom assessment, AI grading & code checker',
			detail:
				'Rebuilt by BSIT Batch 2023 web programmer Angel Saavedra with automated violation tracking, AI essay scoring, and a code checker set for January 2027.'
		},
		{
			metric: 'WCSE',
			title: 'STUDENT & FACULTY RESEARCH AWARDS',
			note: 'Jeju 2025 presenters, ICCCM 2023 & ICHESMET 2022',
			detail:
				'BSIT student presenters in Jeju Island (BERT document classification, BERT/DistilBERT risk classification, 1D-CNN job tier classification), ICCCM 2023 Best Presentation, and ICHESMET 2022 2nd Place Best Paper.'
		}
	];

	const metricFigures = [
		{
			label: 'Completed research',
			value: 70,
			decimals: 0,
			suffix: '',
			note: '2018–2024 academic cycles'
		},
		{
			label: 'Disseminated publications',
			value: 46,
			decimals: 0,
			suffix: '',
			note: 'Refereed and indexed platforms'
		},
		{
			label: 'High-impact indexation',
			value: 89.13,
			decimals: 2,
			suffix: '%',
			note: 'Premier global databases'
		}
	];

	const indexationByYear = [
		{ year: '2018', count: 3 },
		{ year: '2019', count: 10 },
		{ year: '2020', count: 3 },
		{ year: '2021', count: 16 },
		{ year: '2022', count: 7 },
		{ year: '2023', count: 7 },
		{ year: '2024', count: 3 },
		{ year: '2025', count: 10 }
	];

	const indexedTotal = indexationByYear.reduce((sum, entry) => sum + entry.count, 0);
	const indexedPeak = Math.max(...indexationByYear.map((entry) => entry.count));

	const researchYears = facultyResearchByYear.map((entry) => ({
		...entry,
		total: entry.presentations + entry.publications
	}));
	const researchScale = Math.max(...researchYears.map((entry) => entry.total));
	const researchYearSpan = `${facultyResearchByYear[0].year}–${facultyResearchByYear.at(-1)?.year}`;
	const researchTotals = facultyResearchByYear.reduce(
		(sum, entry) => ({
			presentations: sum.presentations + entry.presentations,
			publications: sum.publications + entry.publications
		}),
		{ presentations: 0, publications: 0 }
	);

	const recordTone = (status) => {
		const value = status.toLowerCase();
		if (value.includes('published') || value.includes('indexed')) return 'published';
		if (value.includes('presented')) return 'presented';
		return 'pending';
	};

	const facultyRepository = facultyResearch.map((researcher) => ({
		...researcher,
		records: [...researcher.records]
			.sort((a, b) => b.year - a.year)
			.map((record) => ({
				...record,
				tone: record.status ? recordTone(record.status) : 'pending'
			}))
	}));

	let selectedArea = $state('ALL');
	let activeFacultyIndex = $state(0);
	let facultyStripEl = $state(null);

	const visibleProjects = $derived(
		selectedArea === 'ALL'
			? ongoingProjects
			: ongoingProjects.filter((project) => project.area === selectedArea)
	);

	const toggleFacultyCard = (index) => {
		if (activeFacultyIndex === index) return;
		activeFacultyIndex = index;
		focusFacultyPanel(index);
	};

	const stepFaculty = (direction) => {
		const total = facultyResearch.length;
		activeFacultyIndex = (activeFacultyIndex + direction + total) % total;
		focusFacultyPanel(activeFacultyIndex);
	};

	const focusFacultyPanel = async (index) => {
		await tick();
		const strip = facultyStripEl;
		if (!strip || activeFacultyIndex !== index) return;
		const panel = strip.querySelector(`[data-faculty-index="${index}"]`);
		if (!(panel instanceof HTMLElement)) return;

		const reducedMotion = prefersReducedMotion();
		const vertical = getComputedStyle(strip).flexDirection === 'column';
		const align = (behavior) => {
			const card = panel.getBoundingClientRect();
			const viewport = strip.getBoundingClientRect();

			strip.scrollTo(
				vertical
					? { top: strip.scrollTop + card.top - viewport.top, behavior }
					: {
							left:
								strip.scrollLeft + card.left - viewport.left - (viewport.width - card.width) / 2,
							behavior
						}
			);
		};

		align(reducedMotion ? 'instant' : 'smooth');
		if (reducedMotion) return;

		const resizing = strip
			.getAnimations({ subtree: true })
			.filter(
				(animation) =>
					animation instanceof CSSTransition &&
					['flex-grow', 'flex-basis'].includes(animation.transitionProperty)
			);
		if (resizing.length === 0) return;

		await Promise.allSettled(resizing.map((animation) => animation.finished));
		if (activeFacultyIndex === index) align('smooth');
	};
</script>

<svelte:head>
	<title>Research | DIT-PUP</title>
	<meta
		name="description"
		content="Explore DIT-PUP research policies, agenda alignment, ongoing 2027 projects, productivity metrics, publication indexation, and the faculty research repository."
	/>
</svelte:head>

<main class="research_page">
	<section class="hero_section">
		<div class="hero_bg" aria-hidden="true"></div>
		<div class="hero_content">
			<h1 class="t_display hero_title">RESEARCH</h1>
		</div>
	</section>

	<!-- ══ 1. Policy & Tracks ══ -->
	<section class="content_section policy_section" id="policy">
		<header class="section_header reveal_surface" use:reveal>
			<BookOpen size={26} strokeWidth={1.5} class="section_icon maroon" />
			<h2 class="t_eyebrow">Research Development &amp; Policy Framework</h2>
		</header>
		<hr class="section_divider" />

		<div class="charter">
			<h3 class="charter_title reveal_surface" use:reveal>
				Three pillars carry every research output.
			</h3>

			<ol class="pillar_row" use:reveal={{ threshold: 0.2 }}>
				{#each frameworkPillars as pillar, index (pillar.num)}
					<li class="pillar" style="--col-index: {index}">
						<span class="pillar_num" aria-hidden="true">{pillar.num}</span>
						<h4 class="t_card_name pillar_title">{pillar.title}</h4>
						<p class="t_body_sm pillar_detail">{pillar.detail}</p>
					</li>
				{/each}
			</ol>
		</div>

		<div
			class="trajectory"
			id="trajectory"
			style="--steps: {incentiveTracks.length}"
			use:trajectoryScroll
		>
			<div class="trajectory_pin">
				<div class="trajectory_head">
					<h3 class="trajectory_title reveal_surface" use:reveal>
						From the campus lab to global research linkages.
					</h3>
					{#if researchReport}
						<a
							class="policy_report report-button"
							href={researchReport.href}
							target="_blank"
							rel="external noopener noreferrer"
						>
							<span>View Narrative Report</span>
							<ArrowUpRight size={19} aria-hidden="true" />
							<span class="visually_hidden">(opens in a new tab)</span>
						</a>
					{/if}
				</div>

				<div
					class="trajectory_track"
					role="tablist"
					aria-label="Development priorities"
					style="--progress: {activeTrack / (incentiveTracks.length - 1)}; --scroll: {trackScroll}"
				>
					<span class="track_rail" aria-hidden="true">
						<span class="track_trail"></span>
						<span class="track_fill"></span>
					</span>
					{#each incentiveTracks as track, index (track.title)}
						<button
							type="button"
							role="tab"
							id="track-tab-{index}"
							class="track_stop"
							class:is-passed={index < activeTrack}
							aria-selected={index === activeTrack}
							aria-controls="track-panel"
							tabindex={index === activeTrack ? 0 : -1}
							onclick={() => goToTrack(index)}
							onkeydown={(event) => onTrackKey(event, index)}
						>
							<span class="stop_dot" aria-hidden="true"></span>
							<span class="stop_num" aria-hidden="true">{String(index + 1).padStart(2, '0')}</span>
							<span class="visually_hidden">{track.title}</span>
						</button>
					{/each}
				</div>

				<div
					class="trajectory_panel"
					role="tabpanel"
					id="track-panel"
					aria-labelledby="track-tab-{activeTrack}"
					aria-live="polite"
				>
					{#key activeTrack}
						{@const track = incentiveTracks[activeTrack]}
						<div class="panel_inner">
							<p class="panel_num" aria-hidden="true">
								{String(activeTrack + 1).padStart(2, '0')}<span>
									/{String(incentiveTracks.length).padStart(2, '0')}
								</span>
							</p>
							<div class="panel_copy">
								<h4 class="t_card_name panel_title">{track.title}</h4>
								<p class="t_body panel_detail">{track.detail}</p>
							</div>
							<figure class="panel_photo" class:is_contain={track.photo.fit === 'contain'}>
								<img
									src={track.photo.src}
									alt={track.photo.alt}
									width={track.photo.width}
									height={track.photo.height}
									loading="lazy"
								/>
								<figcaption>{track.photo.caption}</figcaption>
							</figure>
						</div>
					{/key}
				</div>
			</div>
		</div>
	</section>

	<!-- ══ 2. Agenda & Governance: scroll-pinned stage + stakeholder cycle ══ -->
	<section class="content_section agenda_section" id="agenda">
		<header class="section_header reveal_surface" use:reveal>
			<Compass size={26} strokeWidth={1.5} class="section_icon maroon" />
			<h2 class="t_eyebrow">Agenda Alignment &amp; Governance</h2>
		</header>
		<hr class="section_divider" />

		<div class="agenda_story reveal_surface" use:reveal={{ threshold: 0.1 }}>
			<div class="agenda_stage">
				<div class="agenda_readout" aria-hidden="true">
					<p class="agenda_big_num">{String(shownThemeCode).padStart(2, '0')}</p>
					<p class="agenda_big_sub">of 05 CCIS research tracks</p>
				</div>

				<ol class="agenda_ladder" style:--active={agendaIndex} style:--count={agendaThemes.length}>
					<span class="ladder_bar" aria-hidden="true"></span>
					{#each agendaThemes as theme, i (theme.code)}
						<li>
							<button
								type="button"
								class:current={i === agendaIndex}
								aria-current={i === agendaIndex ? 'step' : undefined}
								onclick={() => scrollToAgenda(theme.code)}
							>
								<span class="ladder_code">{theme.code}</span>
								<span class="ladder_name">{theme.area}</span>
								<span class="ladder_sdg">{theme.sdgs[0]}</span>
							</button>
						</li>
					{/each}
				</ol>
			</div>

			<ol class="agenda_chapters" use:agendaChapters>
				{#each agendaThemes as theme, i (theme.code)}
					<li class="agenda_chapter" class:active={i === agendaIndex} id="agenda-{theme.code}">
						<p class="chapter_eyebrow">
							Theme {theme.code} · {theme.frameworks.join(' · ')}
						</p>
						<h3 class="chapter_title">{theme.area}</h3>
						<p class="chapter_pup">{theme.pupTheme}</p>
						<p class="chapter_scope">{theme.scope}</p>
						<ul class="chapter_sdg_list" aria-label="Aligned Sustainable Development Goals">
							{#each theme.sdgs as sdg (sdg)}
								<li>{sdg}</li>
							{/each}
						</ul>
					</li>
				{/each}
			</ol>
		</div>

		<!-- Governance: structured stakeholder matrix + ethics order -->
		<div class="governance_hub reveal_surface" use:reveal={{ threshold: 0.2 }}>
			<div class="cycle_board">
				<h3 class="sub_heading">Stakeholder Cycle</h3>

				<div class="cycle_table_wrap">
					<table class="cycle_table">
						<thead>
							<tr>
								<th scope="col" class="cycle_th_role">Role</th>
								{#each stakeholderStages as stage (stage)}
									<th scope="col" class="cycle_th_stage">{stage}</th>
								{/each}
							</tr>
						</thead>
						<tbody>
							{#each stakeholderRows as row, rIdx (row.role)}
								<tr style:--r={rIdx}>
									<th scope="row" class="cycle_td_role">{row.role}</th>
									{#each row.active as lit, sIdx (sIdx)}
										<td
											class="cycle_td_cell"
											class:is_active={lit}
											aria-label="{row.role} — {stakeholderStages[sIdx]}: {lit ? 'Active' : 'None'}"
										>
											{#if lit}
												<span class="cycle_node" style:--s={sIdx}></span>
											{:else}
												<span class="cycle_empty" aria-hidden="true"></span>
											{/if}
										</td>
									{/each}
								</tr>
							{/each}
						</tbody>
					</table>
				</div>
			</div>

			<aside class="order_sheet" aria-label="Research Ethics Order">
				<div class="order_top">
					<span class="order_tag">EXECUTIVE ORDER NO. 08 · S. 2025</span>
					<ShieldCheck size={20} strokeWidth={1.75} class="order_icon" aria-hidden="true" />
				</div>

				<div class="order_heading_block">
					<p class="order_mandate">MANDATORY ETHICS &amp; REVIEW DIRECTIVE</p>
					<h3>UREC &amp; CLREC / CMREC</h3>
				</div>

				<p class="order_body">
					All research protocols must complete formal submission, technical evaluation, and ethical
					clearance prior to execution.
				</p>

				<ol class="order_steps">
					{#each orderStages as stage}
						<li>
							<span class="order_roman">{stage.step}</span>
							<span>{stage.label}</span>
						</li>
					{/each}
				</ol>
			</aside>
		</div>
	</section>

	<!-- ══ 3. Productivity & Indexation ══ -->
	<section class="content_section productivity_section" id="productivity">
		<header class="section_header reveal_surface" use:reveal>
			<KeyRound size={26} strokeWidth={1.5} class="section_icon maroon" />
			<h2 class="t_eyebrow">Research Productivity &amp; Indexation</h2>
		</header>
		<hr class="section_divider" />

		<article class="productivity_feature">
			<div class="feature_intro" use:reveal={{ threshold: 0.4 }}>
				<h3 class="feature_headline">Seventy completed studies, forty-six of them published.</h3>
				<p class="feature_lede">
					Between 2018 and 2024 the department completed seventy studies. Forty-six were
					disseminated through refereed and indexed platforms, with an 89.13% high-impact indexation
					rate.
				</p>
			</div>

			<dl class="feature_figures" use:reveal={{ threshold: 0.3 }}>
				{#each metricFigures as figure, index (figure.label)}
					<div class="feature_figure" style:--figure-index={index}>
						<dt class="feature_figure_label">{figure.label}</dt>
						<dd class="feature_figure_value">
							<span
								use:countUp={{ to: figure.value, decimals: figure.decimals, delay: index * 150 }}
							>
								{figure.value.toFixed(figure.decimals)}
							</span>{#if figure.suffix}<small>{figure.suffix}</small>{/if}
						</dd>
						<dd class="feature_figure_note">{figure.note}</dd>
					</div>
				{/each}
			</dl>

			<section
				class="feature_indexation reveal_surface"
				aria-labelledby="indexation-title"
				use:reveal={{ threshold: 0.25 }}
			>
				<div class="indexation_summary">
					<h4 id="indexation-title">Indexed articles by year</h4>
					<p>
						Of {indexedTotal} articles from 2018 to 2025, 54 were indexed in Scopus or Web of Science
						and 5 appeared in other refereed journals.
					</p>
				</div>
				<ol class="indexation_bars" use:reveal={{ threshold: 0.3 }}>
					{#each indexationByYear as entry, index (entry.year)}
						<li
							class="indexation_bar"
							class:is_peak={entry.count === indexedPeak}
							style:--bar-share={entry.count / indexedPeak}
							style:--bar-index={index}
						>
							<span class="indexation_value">{entry.count}</span>
							<span class="indexation_column" aria-hidden="true"></span>
							<span class="indexation_year">{entry.year}</span>
						</li>
					{/each}
				</ol>
			</section>
		</article>
	</section>

	<!-- ══ 4. Ongoing Projects & Impact: telemetry + timeline cadence + global recognition ══ -->
	<section class="content_section pipeline_section" id="ongoing-projects">
		<header class="section_header reveal_surface" use:reveal>
			<Layers size={26} strokeWidth={1.5} class="section_icon maroon" />
			<h2 class="t_eyebrow">Ongoing Projects &amp; Impact</h2>
		</header>
		<hr class="section_divider" />

		<div class="telemetry_band" use:reveal={{ threshold: 0.2 }}>
			<div class="telemetry_hero">
				<span class="telemetry_giant" aria-hidden="true">08</span>
				<div class="telemetry_meta">
					<h3 class="sub_heading">Active 2027 Research Pipeline</h3>
					<p>
						<strong>10 researchers</strong> driving <strong>8 studies</strong> across EdTech, Soft Infrastructure,
						and BPO systems.
					</p>
				</div>
			</div>

			<div class="telemetry_visuals">
				<div class="domain_spectrum">
					<span class="mini_label">Domain Distribution</span>
					<ul class="spectrum_list">
						{#each areaBreakdown as row, i (row.name)}
							<li class="spectrum_item" style:--w="{row.share}%" style:--d={i}>
								<div class="spectrum_head">
									<span>{row.name}</span>
									<strong class="spectrum_num">{row.count}</strong>
								</div>
								<div class="spectrum_rail">
									<span class="spectrum_fill" class:is_peak={row.peak}></span>
								</div>
							</li>
						{/each}
					</ul>
				</div>

				<div class="quarter_cadence">
					<span class="mini_label">2027 Quarterly Cadence</span>
					<ol class="cadence_track">
						{#each q2027Breakdown as item, qi (item.q)}
							<li class="cadence_stop" class:is_peak={item.count === 3} style:--d={qi}>
								<span class="cadence_count">{item.count}</span>
								<div class="cadence_well" aria-hidden="true">
									<span class="cadence_fill" style:--h="{item.height}%"></span>
								</div>
								<span class="cadence_q">{item.q}</span>
							</li>
						{/each}
					</ol>
				</div>
			</div>
		</div>

		<div
			class="filter_strip reveal_surface"
			role="group"
			aria-label="Filter ongoing projects"
			use:reveal
		>
			{#each ['ALL', 'EdTech & Innovation', 'Soft Infrastructure', 'BPO & Systems'] as chip (chip)}
				<button
					type="button"
					class="chip_btn"
					class:active={selectedArea === chip}
					onclick={() => (selectedArea = chip)}
				>
					{chip === 'ALL' ? 'All (8)' : chip}
				</button>
			{/each}
		</div>

		<ol class="project_list">
			{#each visibleProjects as proj, i (proj.title)}
				<li class="project_row reveal_row" use:reveal style:--d={i}>
					<span class="proj_idx" aria-hidden="true">0{i + 1}</span>
					<div class="proj_main">
						<h4>{proj.title}</h4>
						<p class="proj_leads">{proj.leads}</p>
					</div>
					<div class="proj_meta">
						<span class="proj_area">{proj.area}</span>
						<time>{proj.date}</time>
					</div>
				</li>
			{/each}
		</ol>

		<div class="impact_ledger reveal_surface" use:reveal={{ threshold: 0.2 }}>
			<h3 class="sub_heading">Global Recognition &amp; Deployment</h3>

			<div class="recognition_grid" use:reveal={{ threshold: 0.25 }}>
				<!-- Card 1: WURI 2025 -->
				<article class="rec_card rec_card_light" style:--rec-i="0">
					<div class="rec_card_top">
						<span class="rec_badge">WURI 2025 GLOBAL RANKING</span>
						<span class="rec_hero_stat">#65</span>
					</div>
					<h4 class="rec_card_title">RESBAC &amp; FLOODDETECTWAZE (I-DRIM)</h4>
					<p class="rec_card_sub">Cooperative &amp; disaster resilience</p>
					<hr class="rec_rule" />
					<p class="rec_card_body">
						Ranked 65th globally in Research Representative Project—pairing BSIT’s RESBAC and BSCS’s
						FloodDetectWaze with cooperative e-commerce and Palayan crop-loss forecasting.
					</p>
					<div class="rec_mini_grid">
						<div class="rec_mini_tile">
							<strong>RESBAC</strong>
							<span>BSIT Cooperative</span>
						</div>
						<div class="rec_mini_tile">
							<strong>I-DRIM</strong>
							<span>Disaster Resilience</span>
						</div>
					</div>
				</article>

				<!-- Card 2: OWBQMS Phase 2 -->
				<article class="rec_card rec_card_light" style:--rec-i="1">
					<div class="rec_card_top">
						<span class="rec_badge">DEPLOYMENT TRACK</span>
						<span class="rec_hero_stat">2025</span>
					</div>
					<h4 class="rec_card_title">OWBQMS PHASE 2 DEPLOYMENT</h4>
					<p class="rec_card_sub">Classroom assessment, AI grading &amp; code checker</p>
					<hr class="rec_rule" />
					<p class="rec_card_body">
						Rebuilt by BSIT Batch 2023 web programmer Angel Saavedra with automated violation
						tracking, AI essay scoring, and a code checker set for January 2027.
					</p>
					<div class="rec_track_list">
						<div class="rec_track_row" style:--meter-fill="100%" style:--meter-i="0">
							<span>AUTOMATED VIOLATION TRACKING</span>
							<div class="rec_meter"><span></span></div>
						</div>
						<div class="rec_track_row" style:--meter-fill="85%" style:--meter-i="1">
							<span>AI ESSAY SCORING</span>
							<div class="rec_meter"><span></span></div>
						</div>
						<div class="rec_track_row" style:--meter-fill="72%" style:--meter-i="2">
							<span>CODE CHECKER (JAN 2027)</span>
							<div class="rec_meter"><span></span></div>
						</div>
					</div>
				</article>

				<!-- Column 3: Stacked Maroon + Gold Recognition Cards -->
				<div class="rec_side_stack" style:--rec-i="2">
					<article class="rec_card rec_card_maroon">
						<span class="rec_kicker_light">INTERNATIONAL FORA</span>
						<div class="rec_side_stat">WCSE</div>
						<h4 class="rec_side_title">Student &amp; Faculty Research Awards</h4>
						<p class="rec_side_body">
							Jeju 2025 presenters, ICCCM 2023 Best Presentation, and ICHESMET 2022 2nd Place Best
							Paper.
						</p>
						<div class="rec_tags">
							<span>JEJU '25</span>
							<span>ICCCM</span>
							<span>ICHESMET</span>
						</div>
					</article>

					<article class="rec_card rec_card_gold">
						<h4 class="rec_gold_title">AI &amp; Applied Systems</h4>
						<p class="rec_gold_body">
							BERT document &amp; risk classification alongside 1D-CNN job tier models advancing
							into applied evaluation.
						</p>
					</article>
				</div>
			</div>
		</div>
	</section>

	<!-- ══ 5. Faculty Repository & Spines ══ -->
	<section class="content_section faculty_section" id="published-research">
		<header class="section_header reveal_surface" use:reveal>
			<Network size={26} strokeWidth={1.5} class="section_icon maroon" />
			<h2 class="t_eyebrow">Faculty Research Repository</h2>
		</header>
		<hr class="section_divider" />

		<div class="faculty_controls reveal_surface" use:reveal>
			<button
				class="faculty_nav_button"
				type="button"
				aria-label="Previous faculty"
				onclick={() => stepFaculty(-1)}
			>
				<ChevronLeft size={22} strokeWidth={3.2} />
			</button>
			<button
				class="faculty_nav_button"
				type="button"
				aria-label="Next faculty"
				onclick={() => stepFaculty(1)}
			>
				<ChevronRight size={22} strokeWidth={3.2} />
			</button>
		</div>

		<div
			class="faculty_repository reveal_surface"
			bind:this={facultyStripEl}
			use:reveal={{ threshold: 0.15 }}
		>
			{#each facultyRepository as researcher, index (researcher.name)}
				{@const isOpen = activeFacultyIndex === index}
				<div class="faculty_panel" class:is_open={isOpen} data-faculty-index={index}>
					<button
						class="faculty_portrait"
						type="button"
						aria-label={researcher.name}
						aria-expanded={isOpen}
						aria-controls="faculty-repository-{index}"
						onclick={() => toggleFacultyCard(index)}
					>
						{#if researcher.image}
							<img
								src={researcher.image.src}
								alt="Portrait of {researcher.name}"
								style:--portrait-x={researcher.image.focusX}
								style:--portrait-y={researcher.image.focusY}
								loading="lazy"
							/>
						{:else}
							<span class="faculty_portrait_symbol" aria-hidden="true">
								<BookOpen strokeWidth={1} />
							</span>
						{/if}
						<span class="faculty_portrait_gradient" aria-hidden="true"></span>
						<span class="faculty_portrait_name" aria-hidden="true">{researcher.name}</span>
						<span class="faculty_portrait_count" aria-hidden="true">
							<strong>{researcher.records.length}</strong>
							<span>Research<br />{researcher.records.length === 1 ? 'Record' : 'Records'}</span>
						</span>
					</button>
					<!-- svelte-ignore a11y_no_noninteractive_tabindex (Keyboard users need to scroll the active research records.) -->
					<div
						class="faculty_page"
						id="faculty-repository-{index}"
						role="region"
						inert={!isOpen}
						aria-label="Research by {researcher.name}"
						tabindex={isOpen ? 0 : undefined}
					>
						<strong class="faculty_page_name">{researcher.name}</strong>
						<ul class="faculty_publications">
							{#each researcher.records as record (`${record.year}:${record.title}`)}
								{@const publication = record.publication}
								<li class="faculty_record">
									<p class="faculty_record_meta">
										<span class="faculty_record_year">
											{#if publication}Presented{/if}
											<time datetime={String(record.year)}>{record.year}</time>
										</span>
										{#if record.status}
											<span class="faculty_record_status tone_{record.tone}">{record.status}</span>
										{/if}
									</p>
									<p class="faculty_record_title">{record.title}</p>
									{#if publication}
										<a class="faculty_record_publication" href={publication.url} rel="external">
											Published in {publication.journal} in
											<time datetime={String(publication.year)}>{publication.year}</time>
										</a>
									{/if}
								</li>
							{/each}
						</ul>
					</div>
				</div>
			{/each}
		</div>

		<figure
			class="research_spines"
			aria-labelledby="faculty-research-by-year"
			use:reveal={{ threshold: 0.15 }}
		>
			<figcaption class="spines_summary">
				<strong class="spines_title" id="faculty-research-by-year">
					BSIT faculty research by year
				</strong>
				<span class="spines_span">{researchYearSpan}</span>
			</figcaption>

			<dl class="spines_totals">
				<div class="spines_total is_publication">
					<dd>{researchTotals.publications}</dd>
					<dt>Publications</dt>
				</div>
				<div class="spines_total is_presentation">
					<dd>{researchTotals.presentations}</dd>
					<dt>Presentations</dt>
				</div>
			</dl>

			<ol class="spines_chart">
				{#each researchYears as entry, index (entry.year)}
					<li class="spine_column" style:--spine-index={index}>
						<span class="spine_year">{entry.year}</span>
						<span class="spine_total" aria-hidden="true">{entry.total}</span>
						<span class="spine" style:--spine-share={entry.total / researchScale}>
							{#if entry.publications}
								<span class="spine_segment is_publication" style:flex-grow={entry.publications}>
									<strong>{entry.publications}</strong>
									<span class="visually_hidden">
										{entry.publications === 1 ? 'publication' : 'publications'},
									</span>
								</span>
							{/if}
							{#if entry.presentations}
								<span class="spine_segment is_presentation" style:flex-grow={entry.presentations}>
									<strong>{entry.presentations}</strong>
									<span class="visually_hidden">
										{entry.presentations === 1 ? 'presentation' : 'presentations'}
									</span>
								</span>
							{/if}
						</span>
					</li>
				{/each}
			</ol>
		</figure>

		<blockquote class="award_strip reveal_surface" use:reveal>
			<Trophy size={26} strokeWidth={1.5} aria-hidden="true" />
			<p>
				<strong>ICHESMET 2022 · 2nd Best Research Paper</strong> — Credit Assessment and Recommendation
				System (CARS) using Naive Bayesian Algorithm.
			</p>
		</blockquote>
	</section>

	<Footer />
</main>

<style>
	:root {
		--color-maroon: #8c0f13;
		--color-maroon-deep: #210000;
		--color-gold: #d49b1d;
		--color-gold-bright: #f7c443;
		--font-body: 'Inter', sans-serif;
		--font-heading: 'Overpass', sans-serif;
	}

	.research_page {
		--ease: cubic-bezier(0.16, 1, 0.3, 1);
		--spring: cubic-bezier(0.34, 1.56, 0.64, 1);
		--rule: color-mix(in srgb, var(--c-gold-dark) 28%, var(--c-shell));
		position: relative;
		isolation: isolate;
		background: #ffffff;
		color: #120f0f;
		min-height: 100vh;
	}

	.research_page > section,
	.research_page > :global(footer) {
		position: relative;
		z-index: 1;
	}

	.hero_section {
		position: relative;
		min-height: 100dvh;
		display: flex;
		align-items: center;
		justify-content: center;
		overflow: hidden;
		background: transparent;
	}

	.hero_bg {
		position: absolute;
		inset: 0;
		background: url('/img/pages/research-hero.jpg') center / cover no-repeat;
		opacity: 0.3;
	}

	.hero_content {
		position: relative;
		z-index: 1;
		padding: 2rem;
	}

	.hero_title {
		position: relative;
		z-index: 1;
		font-family: 'Helvetica', Arial, sans-serif;
		font-size: clamp(4rem, 8vw, 8rem);
		font-weight: 600;
		letter-spacing: 0.05em;
		margin: 0;
		background: linear-gradient(to right, #000000 0%, #941518 80%);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
		color: transparent;
	}

	.content_section {
		width: min(100%, 1660px);
		margin: 0 auto;
		box-sizing: border-box;
		padding: 6.25rem 6.75rem 3rem;
	}

	.policy_section {
		padding-top: 6.75rem;
	}

	.agenda_section,
	.pipeline_section {
		padding-top: 9.5rem;
	}

	.section_header {
		display: flex;
		align-items: center;
		gap: 0.85rem;
	}

	.section_header :global(.t_eyebrow) {
		display: inline-block;
	}

	:global(.section_icon.maroon) {
		color: var(--c-maroon);
		flex-shrink: 0;
	}

	.section_divider {
		border: none;
		border-top: 1.5px solid rgba(0, 0, 0, 0.42);
		margin: 3.25rem 0 6.5rem;
	}

	.sub_heading {
		margin: 0;
		font-family: var(--font-heading);
		font-size: clamp(1rem, 1.3vw, 1.35rem);
		font-weight: 800;
		letter-spacing: 0.1em;
		text-transform: uppercase;
		color: var(--color-maroon);
	}

	.mini_label {
		display: block;
		font-family: var(--font-heading);
		font-size: 0.75rem;
		font-weight: 800;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: var(--color-maroon);
		margin-bottom: 1rem;
	}

	/* ── 1. Policy: pillar row + campus-to-global trajectory ── */
	.charter_title,
	.trajectory_title {
		margin: 0 0 clamp(2.5rem, 4.5vw, 4.5rem);
		max-width: 18ch;
		font-family: var(--font-display);
		font-size: clamp(2.25rem, 4.6vw, 5rem);
		font-weight: 800;
		letter-spacing: -0.035em;
		line-height: 1.02;
		text-wrap: balance;
	}

	.charter_title {
		color: var(--c-maroon);
		background-image: var(--grad-title);
		-webkit-background-clip: text;
		background-clip: text;
		-webkit-text-fill-color: transparent;
	}

	/* Three pillars as one ruled row of columns. */
	.pillar_row {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		margin: 0;
		padding: 0;
		list-style: none;
		border-top: 2px solid var(--c-maroon);
	}

	.pillar {
		display: flex;
		flex-direction: column;
		padding: clamp(1.75rem, 2.8vw, 2.75rem) clamp(1.25rem, 2.8vw, 3rem) 0;
	}

	.pillar:first-child {
		padding-inline-start: 0;
	}

	.pillar:last-child {
		padding-inline-end: 0;
	}

	.pillar + .pillar {
		border-inline-start: 1px solid var(--rule);
	}

	/* Line-height 1 plus a little block padding keeps the gradient fill from
	   clipping the glyph tops and bottoms. */
	.pillar_num {
		align-self: flex-start;
		padding-block: 0.06em;
		font-family: var(--font-heading);
		font-size: clamp(3.5rem, 6.5vw, 7rem);
		font-weight: 800;
		line-height: 1;
		letter-spacing: -0.03em;
		font-variant-numeric: tabular-nums;
		background-image: var(--grad-gold);
		-webkit-background-clip: text;
		background-clip: text;
		-webkit-text-fill-color: transparent;
		color: var(--c-gold-dark);
		padding-inline-end: 0.08em;
	}

	.pillar_title {
		margin: clamp(1rem, 1.6vw, 1.5rem) 0 0;
		color: var(--c-maroon);
		text-wrap: balance;
	}

	.pillar_detail {
		max-width: 40ch;
		margin: 0.75rem 0 0;
		color: var(--c-ink);
		line-height: 1.6;
	}

	/* ── Trajectory band ── */
	.trajectory {
		position: relative;
		isolation: isolate;
		margin-top: clamp(5rem, 8vw, 9rem);
		color: var(--c-surface);
	}

	.trajectory_pin {
		position: relative;
		padding-block: clamp(3.5rem, 6vw, 7rem);
	}

	.trajectory::before {
		content: '';
		position: absolute;
		z-index: -1;
		inset: 0 calc(50% - 50vw);
		background:
			radial-gradient(
				ellipse 60% 80% at 85% 0%,
				color-mix(in srgb, var(--c-maroon) 70%, transparent),
				transparent 70%
			),
			linear-gradient(115deg, var(--c-maroon-deep), var(--c-maroon-mid));
	}

	/* Faint oversized wordmark behind the band. */
	.trajectory_pin::after {
		content: 'GLOBAL';
		position: absolute;
		z-index: -1;
		inset: auto 0 -0.08em;
		overflow: hidden;
		font: 800 clamp(4rem, 13vw, 15rem) / 1 var(--font-display);
		letter-spacing: -0.04em;
		white-space: nowrap;
		text-align: right;
		color: color-mix(in srgb, var(--c-surface) 4%, transparent);
		pointer-events: none;
	}

	.trajectory_head {
		display: flex;
		flex-wrap: wrap;
		align-items: flex-end;
		justify-content: space-between;
		gap: 1.5rem 3rem;
		margin-bottom: clamp(2.5rem, 4.5vw, 4.5rem);
	}

	.trajectory_title {
		margin: 0;
		color: var(--c-surface);
	}

	.trajectory_track {
		position: relative;
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		margin-bottom: clamp(2.5rem, 4.5vw, 4.5rem);
	}

	.track_rail {
		position: absolute;
		top: 11px;
		inset-inline: 12.5%;
		height: 2px;
		background: color-mix(in srgb, var(--c-surface) 26%, transparent);
	}

	.track_trail,
	.track_fill {
		position: absolute;
		inset: 0;
		transform-origin: 0 50%;
	}

	/* Faint line that follows the scroll exactly; the solid fill snaps to stops. */
	.track_trail {
		background: color-mix(in srgb, var(--c-gold-light) 45%, transparent);
		transform: scaleX(var(--scroll, 0));
	}

	.track_fill {
		background: var(--grad-gold);
		transform-origin: 0 50%;
		transform: scaleX(var(--progress, 0));
		transition: transform 0.7s cubic-bezier(0.65, 0, 0.35, 1);
	}

	.track_stop {
		position: relative;
		display: grid;
		justify-items: center;
		gap: 0.6rem;
		padding: 0 0.5rem 0.5rem;
		border: 0;
		background: none;
		color: color-mix(in srgb, var(--c-surface) 62%, transparent);
		font: inherit;
		text-align: center;
		cursor: pointer;
		transition: color 0.25s ease;
	}

	.stop_dot {
		width: 24px;
		height: 24px;
		box-sizing: border-box;
		border: 2px solid color-mix(in srgb, var(--c-surface) 45%, transparent);
		border-radius: 50%;
		background: var(--c-maroon-deep);
		transition:
			border-color 0.3s ease,
			background 0.3s ease,
			scale 0.4s cubic-bezier(0.34, 1.56, 0.64, 1),
			box-shadow 0.4s ease;
	}

	.track_stop.is-passed .stop_dot {
		border-color: var(--c-gold);
		background: var(--c-gold);
		scale: 0.6;
	}

	.track_stop[aria-selected='true'] .stop_dot {
		border-color: var(--c-gold-light);
		background: var(--c-gold-light);
		box-shadow: 0 0 0 8px color-mix(in srgb, var(--c-gold-light) 22%, transparent);
	}

	.stop_num {
		font: 800 var(--fs-xl) / 1 var(--font-heading);
		font-variant-numeric: tabular-nums;
	}

	.track_stop[aria-selected='true'] {
		color: var(--c-surface);
	}

	.track_stop[aria-selected='true'] .stop_num {
		color: var(--c-gold-light);
	}

	.trajectory_track {
		padding-bottom: 0;
	}

	.track_stop:hover {
		color: var(--c-surface);
	}

	.track_stop:focus-visible,
	.policy_report:focus-visible {
		outline: 2px solid var(--c-gold-light);
		outline-offset: 6px;
	}

	.trajectory_panel {
		border-top: 1px solid color-mix(in srgb, var(--c-surface) 26%, transparent);
		padding-top: clamp(2rem, 3.5vw, 3.5rem);
	}

	.panel_inner {
		display: grid;
		grid-template-columns: auto minmax(0, 1fr) minmax(0, 0.95fr);
		gap: clamp(1.5rem, 3.5vw, 4rem);
		align-items: start;
	}

	.panel_num {
		margin: 0;
		padding-block: 0.06em;
		font: 800 clamp(5rem, 10vw, 11rem) / 1 var(--font-heading);
		letter-spacing: -0.05em;
		font-variant-numeric: tabular-nums;
		background-image: var(--grad-gold);
		-webkit-background-clip: text;
		background-clip: text;
		-webkit-text-fill-color: transparent;
		color: var(--c-gold-light);
		padding-inline-end: 0.08em;
	}

	.panel_num span {
		font-size: 0.28em;
		letter-spacing: 0;
		-webkit-text-fill-color: color-mix(in srgb, var(--c-surface) 55%, transparent);
	}

	.panel_title {
		margin: 0;
		color: var(--c-surface);
		text-wrap: balance;
	}

	.panel_detail {
		max-width: 52ch;
		margin: 1rem 0 0;
		font-size: var(--fs-sm);
		line-height: 1.6;
		color: color-mix(in srgb, var(--c-surface) 88%, transparent);
	}

	.panel_photo {
		margin: 0;
	}

	.panel_photo img {
		display: block;
		width: 100%;
		aspect-ratio: 16 / 10;
		height: auto;
		object-fit: cover;
		border-bottom: 4px solid var(--c-gold);
		background: color-mix(in srgb, #000 30%, var(--c-maroon-deep));
	}

	.panel_photo.is_contain img {
		object-fit: contain;
		padding-block: 0.75rem;
		box-sizing: border-box;
	}

	.panel_photo figcaption {
		margin-top: 0.75rem;
		font: italic 0.95rem / 1.45 var(--font-body);
		color: color-mix(in srgb, var(--c-surface) 75%, transparent);
	}

	.policy_report {
		flex-shrink: 0;
	}

	/* Pinned mode: the band holds still for one viewport while the page scrolls
	   through one stretch per priority. */
	@media (min-height: 560px) {
		.trajectory {
			height: calc(100svh + (var(--steps) - 1) * 70svh);
		}

		.trajectory_pin {
			position: sticky;
			top: 0;
			display: flex;
			flex-direction: column;
			height: 100svh;
			box-sizing: border-box;
			padding-block: clamp(1.5rem, 7svh, 4.5rem);
			overflow: hidden;
		}

		.trajectory_head {
			margin-bottom: clamp(1.5rem, 5svh, 3.5rem);
		}

		.trajectory_title {
			font-size: clamp(1.9rem, min(3.8vw, 6svh), 4rem);
			max-width: 22ch;
		}

		.trajectory_track {
			margin-bottom: clamp(1.25rem, 4svh, 3rem);
		}

		.trajectory_panel {
			flex: 1;
			min-height: 0;
			padding-top: clamp(1.25rem, 4svh, 3rem);
		}

		.panel_num {
			font-size: clamp(4rem, min(10vw, 17svh), 11rem);
		}

		.panel_photo img {
			max-height: 36svh;
		}
	}

	@media (max-width: 1180px) {
		.panel_inner {
			grid-template-columns: auto minmax(0, 1fr);
		}

		.panel_photo {
			grid-column: 1 / -1;
			max-width: 40rem;
		}
	}

	@media (max-width: 860px) {
		.pillar_row {
			grid-template-columns: minmax(0, 1fr);
		}

		.pillar {
			display: grid;
			grid-template-columns: auto minmax(0, 1fr);
			column-gap: 1.25rem;
			padding: 1.75rem 0;
		}

		.pillar + .pillar {
			border-inline-start: 0;
			border-top: 1px solid var(--rule);
		}

		.pillar_num {
			grid-row: 1 / 3;
			font-size: clamp(2.75rem, 12vw, 4.5rem);
		}

		.pillar_title {
			margin-top: 0.2rem;
			overflow-wrap: anywhere;
		}

		.panel_inner {
			grid-template-columns: minmax(0, 1fr);
			gap: 1.25rem;
		}

		.panel_num {
			font-size: clamp(4rem, 20vw, 6rem);
		}
	}

	@media (max-width: 860px) and (min-height: 560px) {
		.panel_num {
			display: none;
		}

		.panel_inner {
			gap: 1rem;
		}

		.panel_detail {
			margin-top: 0.6rem;
			font-size: 0.95rem;
		}

		.panel_photo img {
			max-height: 24svh;
		}

		.panel_photo figcaption {
			margin-top: 0.5rem;
			font-size: 0.85rem;
		}
	}

	@media (max-width: 560px) and (min-height: 560px) {
		.trajectory_pin {
			padding-block: clamp(1.25rem, 4svh, 2.5rem);
		}

		.trajectory_head {
			gap: 1rem;
			margin-bottom: clamp(1rem, 3svh, 2rem);
		}

		.trajectory_title {
			font-size: clamp(1.6rem, 7.5vw, 2.1rem);
		}

		.panel_title {
			font-size: 1.2rem;
		}

		/* The photo takes whatever height is left so the band always fits. */
		.trajectory_panel,
		.panel_inner,
		.panel_photo {
			display: flex;
			flex-direction: column;
			min-height: 0;
		}

		.panel_inner {
			flex: 1;
			align-items: stretch;
		}

		.panel_photo {
			flex: 0 1 auto;
		}

		.panel_photo img {
			flex: 0 1 auto;
			min-height: 0;
			height: 22svh;
			max-height: none;
			aspect-ratio: auto;
		}

		/* The image's alt text still describes it; the caption is cut for room. */
		.panel_photo figcaption {
			display: none;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.track_fill,
		.stop_dot {
			transition: none;
		}
	}

	@media (max-width: 560px) {
		.stop_num {
			font-size: 1rem;
		}

		.track_stop {
			padding-inline: 0.15rem;
		}
	}

	@media (prefers-reduced-motion: no-preference) {
		.pillar_row:global(.reveal-pending) {
			border-top-color: transparent;
		}

		.pillar_row:global(.reveal-pending) .pillar {
			opacity: 0;
		}

		.pillar_row:global(.reveal-pending.is-revealed) {
			border-top-color: var(--c-maroon);
			transition: border-color 0.6s ease;
		}

		.pillar_row:global(.reveal-pending.is-revealed) .pillar {
			opacity: 1;
			animation: metric-in 0.7s cubic-bezier(0.22, 1, 0.36, 1) backwards;
			animation-delay: calc(0.1s + var(--col-index) * 0.14s);
		}

		.panel_inner > * {
			animation: metric-in 0.55s cubic-bezier(0.22, 1, 0.36, 1) backwards;
		}

		.panel_inner > :nth-child(2) {
			animation-delay: 0.07s;
		}

		.panel_inner > :nth-child(3) {
			animation-delay: 0.14s;
		}
	}

	@media (forced-colors: active) {
		.track_stop[aria-selected='true'] .stop_dot {
			forced-color-adjust: none;
			background: Highlight;
		}
	}

	/* ── 2. Scroll-pinned Agenda Stage + Chapters ── */
	.agenda_story {
		width: min(100%, 1444px);
		margin: 0 auto;
		display: grid;
		grid-template-columns: minmax(0, 5fr) minmax(0, 6fr);
		gap: clamp(32px, 5vw, 96px);
	}

	.agenda_stage {
		position: sticky;
		top: 14vh;
		align-self: start;
		display: grid;
		gap: clamp(22px, 2.6vw, 44px);
	}

	.agenda_big_num {
		margin: 0;
		font-family: var(--font-display);
		font-size: clamp(96px, 13vw, 240px);
		font-weight: 800;
		line-height: 0.85;
		letter-spacing: -0.05em;
		font-variant-numeric: tabular-nums;
		background: var(--grad-title);
		-webkit-background-clip: text;
		background-clip: text;
		-webkit-text-fill-color: transparent;
	}

	.agenda_big_sub {
		margin: 10px 0 0;
		font-family: var(--font-heading);
		font-size: 0.9rem;
		font-weight: 700;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: var(--color-maroon);
	}

	.agenda_ladder {
		list-style: none;
		position: relative;
		display: grid;
		margin: 0;
		padding: 0;
		border-block-start: 1px solid var(--rule);
	}

	.agenda_ladder li {
		border-block-end: 1px solid var(--rule);
	}

	.ladder_bar {
		position: absolute;
		inset-block-start: 0;
		inset-inline-start: 0;
		width: 3px;
		height: calc(100% / var(--count));
		background: var(--grad-gold);
		translate: 0 calc(var(--active) * 100%);
		transition: translate 0.5s var(--ease);
	}

	.agenda_ladder button {
		display: grid;
		grid-template-columns: 2.6em minmax(0, 1fr) auto;
		align-items: center;
		gap: 12px;
		width: 100%;
		padding: clamp(12px, 1.1vw, 18px) 4px clamp(12px, 1.1vw, 18px) 18px;
		color: #555;
		text-align: start;
		background: none;
		border: 0;
		cursor: pointer;
		font: inherit;
		transition: color 0.3s ease;
	}

	.agenda_ladder button.current,
	.agenda_ladder button:hover {
		color: var(--color-maroon-deep);
	}

	.ladder_code {
		font-family: var(--font-heading);
		font-weight: 800;
		color: var(--color-maroon);
	}

	.ladder_name {
		font-family: var(--font-heading);
		font-size: clamp(0.9rem, 1.05vw, 1.1rem);
		font-weight: 700;
	}

	.ladder_sdg {
		font-family: var(--font-heading);
		font-size: 0.75rem;
		font-weight: 800;
		color: var(--color-maroon);
	}

	.agenda_chapters {
		list-style: none;
		margin: 0;
		padding: 0;
	}

	.agenda_chapter {
		display: flex;
		flex-direction: column;
		justify-content: center;
		min-height: 62vh;
		padding-inline-start: clamp(20px, 2vw, 36px);
		border-inline-start: 2px solid rgba(0, 0, 0, 0.12);
		opacity: 0.32;
		transition:
			opacity 0.45s ease,
			border-color 0.45s ease;
	}

	.agenda_chapter.active {
		opacity: 1;
		border-inline-start-color: var(--color-gold);
	}

	.chapter_eyebrow {
		margin: 0 0 10px;
		font-family: var(--font-heading);
		font-size: 0.8rem;
		font-weight: 800;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: var(--color-maroon);
	}

	.chapter_title {
		margin: 0;
		font-family: var(--font-display);
		font-size: clamp(28px, 3vw, 52px);
		font-weight: 800;
		line-height: 1.05;
		color: var(--color-maroon);
		text-wrap: balance;
	}

	.chapter_pup {
		margin: 14px 0 0;
		font-family: var(--font-heading);
		font-size: 1rem;
		font-weight: 700;
		color: var(--color-maroon-deep);
	}

	.chapter_scope {
		margin: 12px 0 0;
		max-width: 46ch;
		font-family: var(--font-body);
		font-size: 1.02rem;
		line-height: 1.55;
		color: #242424;
	}

	.chapter_sdg_list {
		list-style: none;
		display: flex;
		flex-wrap: wrap;
		gap: 14px;
		margin: 18px 0 0;
		padding: 0;
	}

	.chapter_sdg_list li {
		font-family: var(--font-heading);
		font-size: 0.82rem;
		font-weight: 800;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: var(--color-maroon);
		padding-inline-start: 10px;
		border-inline-start: 2.5px solid var(--color-gold);
	}

	/* ── Governance Hub: PUP Maroon & Gold Balanced Surfaces ── */
	.governance_hub {
		width: min(100%, 1444px);
		margin: clamp(56px, 6vw, 96px) auto 0;
		display: grid;
		grid-template-columns: minmax(0, 1.8fr) minmax(0, 1.1fr);
		gap: clamp(24px, 3.5vw, 48px);
		align-items: stretch;
	}

	.cycle_board {
		background: #ffffff;
		border: 1px solid rgba(140, 15, 19, 0.18);
		border-radius: 16px;
		padding: clamp(1.5rem, 2.6vw, 2.25rem);
		display: flex;
		flex-direction: column;
		gap: 1.35rem;
	}

	.cycle_table_wrap {
		overflow-x: auto;
	}

	.cycle_table {
		width: 100%;
		border-collapse: collapse;
		min-width: 560px;
	}

	.cycle_th_role {
		text-align: left;
		padding: 0 0.75rem 0.85rem 0.25rem;
		font-family: var(--font-heading);
		font-size: 0.72rem;
		font-weight: 800;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: var(--color-maroon);
		border-bottom: 1.5px solid var(--color-maroon);
	}

	.cycle_th_stage {
		text-align: center;
		padding: 0 0.45rem 0.85rem;
		font-family: var(--font-heading);
		font-size: 0.66rem;
		font-weight: 800;
		letter-spacing: 0.1em;
		text-transform: uppercase;
		line-height: 1.3;
		color: var(--color-maroon);
		border-bottom: 1.5px solid var(--color-maroon);
	}

	.cycle_table tbody tr {
		border-bottom: 1px solid rgba(0, 0, 0, 0.08);
		transition: background 0.2s ease;
	}

	.cycle_table tbody tr:last-child {
		border-bottom: 0;
	}

	.cycle_table tbody tr:hover {
		background: #fcfbf7;
	}

	.cycle_td_role {
		text-align: left;
		padding: 0.9rem 0.75rem 0.9rem 0.25rem;
		font-family: var(--font-body);
		font-size: 0.9rem;
		font-weight: 700;
		color: var(--color-maroon-deep);
	}

	.cycle_td_cell {
		text-align: center;
		padding: 0.9rem 0.45rem;
		vertical-align: middle;
	}

	.cycle_td_cell.is_active {
		background: rgba(212, 155, 29, 0.07);
	}

	.cycle_node {
		display: inline-block;
		width: 12px;
		height: 12px;
		border-radius: 50%;
		background: var(--color-maroon);
		box-shadow: 0 0 0 3px var(--color-gold-bright);
		transition: transform 0.25s var(--spring);
	}

	.cycle_table tbody tr:hover .cycle_node {
		transform: scale(1.15);
	}

	.cycle_empty {
		display: inline-block;
		width: 8px;
		height: 1.5px;
		background: rgba(0, 0, 0, 0.2);
	}

	.order_sheet {
		background: #fcfbf7;
		border: 1px solid rgba(140, 15, 19, 0.24);
		border-radius: 16px;
		padding: clamp(1.5rem, 2.5vw, 2.15rem);
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		gap: 1.15rem;
	}

	.order_top {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
		padding-bottom: 0.75rem;
		border-bottom: 1.5px solid var(--color-gold);
	}

	.order_tag {
		font-family: var(--font-heading);
		font-size: 0.7rem;
		font-weight: 800;
		letter-spacing: 0.16em;
		text-transform: uppercase;
		color: var(--color-maroon);
	}

	.order_sheet :global(.order_icon) {
		color: var(--color-maroon);
		flex-shrink: 0;
	}

	.order_heading_block {
		display: flex;
		flex-direction: column;
		gap: 0.3rem;
	}

	.order_mandate {
		margin: 0;
		font-family: var(--font-heading);
		font-size: 0.66rem;
		font-weight: 800;
		letter-spacing: 0.15em;
		text-transform: uppercase;
		color: #8a5600;
	}

	.order_sheet h3 {
		margin: 0;
		font-family: var(--font-heading);
		font-size: clamp(1.15rem, 1.45vw, 1.4rem);
		font-weight: 800;
		letter-spacing: 0.06em;
		text-transform: uppercase;
		color: var(--color-maroon);
	}

	.order_body {
		margin: 0;
		font-size: 0.92rem;
		line-height: 1.55;
		color: #262626;
	}

	.order_steps {
		list-style: none;
		margin: 0;
		padding: 0.85rem 0 0;
		border-top: 1px solid rgba(140, 15, 19, 0.15);
		display: grid;
		gap: 0.5rem;
	}

	.order_steps li {
		display: flex;
		align-items: baseline;
		gap: 0.75rem;
		font-family: var(--font-body);
		font-size: 0.84rem;
		font-weight: 600;
		color: var(--color-maroon-deep);
	}

	.order_roman {
		font-family: var(--font-heading);
		font-size: 0.75rem;
		font-weight: 800;
		letter-spacing: 0.08em;
		color: var(--color-maroon);
		min-width: 1.5rem;
	}

	/* ── 3. Productivity & Indexation ── */
	.productivity_section {
		padding-top: 11rem;
	}

	.productivity_feature {
		width: min(100%, 1444px);
		margin: 0 auto;
		font-family: var(--font-body);
		color: var(--c-ink);
	}

	.feature_headline {
		margin: 0;
		max-width: 22ch;
		font-family: var(--font-heading);
		font-size: clamp(1.9rem, 3.6vw, 3.25rem);
		font-weight: 800;
		line-height: 1.1;
		color: var(--color-maroon);
		text-wrap: balance;
	}

	.feature_lede {
		max-width: 62ch;
		margin: clamp(0.9rem, 1.6vw, 1.25rem) 0 0;
		font-size: clamp(1rem, 1.3vw, 1.2rem);
		line-height: 1.6;
		color: #2c2c2c;
	}

	.feature_figures {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		margin: clamp(2rem, 4vw, 3rem) 0;
		border-top: 1.5px solid var(--color-gold);
		border-bottom: 1.5px solid var(--color-gold);
	}

	.feature_figure {
		position: relative;
		display: flex;
		flex-direction: column;
		padding: clamp(1.25rem, 2.4vw, 2rem) clamp(1rem, 2.4vw, 2rem);
	}

	.feature_figure:first-child {
		padding-left: 0;
	}

	.feature_figure + .feature_figure {
		border-left: 1px solid rgba(140, 15, 19, 0.14);
	}

	.feature_figure::after {
		content: '';
		position: absolute;
		left: clamp(1rem, 2.4vw, 2rem);
		right: clamp(1rem, 2.4vw, 2rem);
		bottom: -1.5px;
		height: 3px;
		background: linear-gradient(90deg, #ca8106, #fac549);
		transform: scaleX(0);
		transform-origin: left center;
		transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
	}

	.feature_figure:first-child::after {
		left: 0;
	}

	.feature_figure_value {
		order: -1;
		margin: 0 0 0.6rem;
		font-family: var(--font-heading);
		font-size: clamp(3rem, 6vw, 5.5rem);
		font-weight: 800;
		line-height: 1;
		color: var(--color-maroon);
		font-variant-numeric: tabular-nums;
		transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
	}

	@media (hover: hover) {
		.feature_figure:hover::after {
			transform: scaleX(1);
		}

		.feature_figure:hover .feature_figure_value {
			transform: translateY(-4px);
		}
	}

	.feature_figure_value small {
		font-size: 0.55em;
	}

	.feature_figure_label {
		font-size: clamp(0.72rem, 0.9vw, 0.85rem);
		font-weight: 700;
		letter-spacing: 0.14em;
		line-height: 1.3;
		text-transform: uppercase;
	}

	.feature_figure_note {
		margin: 0.3rem 0 0;
		font-size: 0.95rem;
		line-height: 1.45;
		color: #555;
	}

	.feature_indexation {
		display: grid;
		grid-template-columns: minmax(0, 1fr) minmax(0, 2.4fr);
		align-items: center;
		gap: clamp(1.5rem, 4vw, 4rem);
		padding: clamp(1.25rem, 3vw, 2.5rem);
		border: 1px solid rgba(140, 15, 19, 0.18);
		border-radius: 16px;
		background: #fcfbf7;
	}

	.indexation_summary h4 {
		margin: 0;
		font-family: var(--font-heading);
		font-size: clamp(1.25rem, 2vw, 1.85rem);
		font-weight: 800;
		line-height: 1.2;
		color: var(--color-maroon);
		text-wrap: balance;
	}

	.indexation_summary p {
		max-width: 44ch;
		margin: 0.65rem 0 0;
		font-size: 0.98rem;
		line-height: 1.55;
		color: #555;
	}

	.indexation_bars {
		display: flex;
		align-items: flex-end;
		gap: clamp(0.35rem, 0.8vw, 0.6rem);
		height: clamp(11rem, 16vw, 14rem);
		margin: 0;
		padding: 0;
		list-style: none;
	}

	.indexation_bar {
		flex: 1 1 0;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: flex-end;
		min-width: 0;
		height: 100%;
		cursor: default;
		transition: opacity 0.3s ease;
	}

	.indexation_value {
		margin-bottom: 0.3rem;
		font-family: var(--font-heading);
		font-size: 0.9rem;
		font-weight: 800;
		color: var(--color-maroon);
		transition:
			transform 0.35s cubic-bezier(0.22, 1, 0.36, 1),
			filter 0.3s ease;
	}

	.indexation_column {
		width: 75%;
		height: calc((100% - 3.2rem) * var(--bar-share));
		border-radius: 6px 6px 0 0;
		background: linear-gradient(0deg, #ca8106, #fac549);
		transform-origin: bottom center;
		transition:
			transform 0.35s cubic-bezier(0.22, 1, 0.36, 1),
			filter 0.3s ease;
	}

	@media (hover: hover) {
		.indexation_bars:hover .indexation_bar:not(:hover) {
			opacity: 0.4;
		}

		.indexation_bar:hover .indexation_value {
			transform: translateY(-4px) scale(1.15);
		}

		.indexation_bar:hover .indexation_column {
			filter: brightness(1.08) saturate(1.1);
		}
	}

	.indexation_bar.is_peak .indexation_column {
		background: linear-gradient(180deg, #941518, #3a0505);
	}

	.indexation_year {
		width: 100%;
		margin-top: 0;
		padding-top: 0.4rem;
		border-top: 1.5px solid var(--color-gold);
		font-family: var(--font-heading);
		font-size: clamp(0.68rem, 0.85vw, 0.8rem);
		font-weight: 700;
		letter-spacing: 0.06em;
		text-align: center;
		color: var(--color-maroon);
	}

	/* ── 4. Ongoing Projects & Impact ── */
	.telemetry_band {
		width: min(100%, 1444px);
		margin: 0 auto 3rem;
		border-block: 1.5px solid var(--color-maroon-deep);
		padding-block: clamp(2rem, 3.5vw, 3.25rem);
		display: grid;
		gap: clamp(2rem, 3.5vw, 3.5rem);
	}

	.telemetry_hero {
		display: flex;
		flex-wrap: wrap;
		align-items: flex-end;
		gap: clamp(1rem, 3vw, 2.5rem);
	}

	.telemetry_giant {
		font-family: var(--font-display);
		font-size: clamp(4.5rem, 9vw, 8.5rem);
		font-weight: 800;
		line-height: 0.82;
		letter-spacing: -0.05em;
		background: var(--grad-title);
		-webkit-background-clip: text;
		background-clip: text;
		-webkit-text-fill-color: transparent;
	}

	.telemetry_meta p {
		margin: 0.45rem 0 0;
		font-size: clamp(1rem, 1.25vw, 1.2rem);
		color: #262626;
		max-width: 48ch;
	}

	.telemetry_meta strong {
		color: var(--color-maroon);
	}

	.telemetry_visuals {
		display: grid;
		grid-template-columns: minmax(0, 1.45fr) minmax(0, 1fr);
		gap: clamp(2rem, 4vw, 4.5rem);
		align-items: end;
	}

	.spectrum_list {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-direction: column;
		gap: 0.95rem;
	}

	.spectrum_head {
		display: flex;
		justify-content: space-between;
		align-items: baseline;
		font-size: 0.92rem;
		font-weight: 700;
		margin-bottom: 0.35rem;
	}

	.spectrum_num {
		font-family: var(--font-heading);
		font-size: 1.15rem;
		font-weight: 800;
		color: var(--color-maroon);
		font-variant-numeric: tabular-nums;
	}

	.spectrum_rail {
		position: relative;
		height: 10px;
		background: rgba(140, 15, 19, 0.08);
		border-radius: 999px;
		overflow: hidden;
	}

	.spectrum_fill {
		display: block;
		height: 100%;
		width: var(--w);
		border-radius: 999px;
		background: linear-gradient(90deg, #ca8106, #fac549);
		transform-origin: left center;
		transition:
			transform 0.7s var(--ease),
			filter 0.3s ease;
	}

	.spectrum_item:hover .spectrum_fill {
		filter: brightness(1.08);
	}

	.spectrum_fill.is_peak {
		background: linear-gradient(90deg, var(--color-maroon), #c61c22);
	}

	.cadence_track {
		list-style: none;
		margin: 0;
		padding: 0;
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		gap: 1rem;
		align-items: end;
		height: 12.5rem;
		border-bottom: 1.5px solid var(--color-gold);
	}

	.cadence_stop {
		height: 100%;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: flex-end;
	}

	.cadence_count {
		font-family: var(--font-heading);
		font-size: clamp(1.35rem, 2vw, 1.8rem);
		font-weight: 800;
		line-height: 1;
		color: var(--color-maroon);
		margin-bottom: 0.45rem;
		transition: transform 0.35s var(--spring);
	}

	.cadence_well {
		width: 68%;
		flex: 0 0 calc((100% - 3.6rem) * var(--h) / 100);
		min-height: 0.45rem;
		border-radius: 10px 10px 0 0;
		overflow: hidden;
		background: rgba(140, 15, 19, 0.07);
		display: flex;
		align-items: flex-end;
	}

	.cadence_fill {
		width: 100%;
		height: 100%;
		background: linear-gradient(0deg, #ca8106, #fac549);
		transform-origin: bottom center;
		transition: transform 0.45s var(--ease);
	}

	.cadence_stop.is_peak .cadence_fill {
		background: linear-gradient(180deg, #941518 0%, #3a0505 100%);
	}

	.cadence_stop:hover .cadence_count {
		transform: translateY(-4px) scale(1.12);
	}

	.cadence_stop:hover .cadence_fill {
		transform: scaleY(1.05);
	}

	.cadence_q {
		font-family: var(--font-heading);
		font-size: 0.85rem;
		font-weight: 800;
		letter-spacing: 0.1em;
		color: var(--color-maroon);
		padding-top: 0.55rem;
	}

	.filter_strip {
		width: min(100%, 1444px);
		margin: 0 auto 1.25rem;
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
	}

	.chip_btn {
		border: 1px solid rgba(140, 15, 19, 0.24);
		background: #fff;
		color: var(--color-maroon);
		font-family: var(--font-heading);
		font-size: 0.8rem;
		font-weight: 800;
		letter-spacing: 0.08em;
		text-transform: uppercase;
		padding: 0.5rem 1rem;
		border-radius: 999px;
		cursor: pointer;
		transition:
			background 0.2s ease,
			color 0.2s ease,
			transform 0.25s var(--spring);
	}

	.chip_btn:hover {
		transform: translateY(-2px);
		background: #fcfbf7;
	}

	.chip_btn.active {
		background: var(--color-maroon);
		border-color: var(--color-maroon);
		color: #fff;
	}

	.project_list {
		list-style: none;
		width: min(100%, 1444px);
		margin: 0 auto 3.5rem;
		padding: 0;
		border-top: 1.5px solid var(--color-maroon-deep);
	}

	.project_row {
		display: grid;
		grid-template-columns: 4rem minmax(0, 1fr) auto;
		align-items: center;
		gap: 1.25rem;
		padding: 1.25rem 0.5rem;
		border-bottom: 1px solid rgba(0, 0, 0, 0.1);
		transition:
			background 0.25s ease,
			padding-left 0.35s var(--ease);
	}

	.project_row:hover {
		background: #fcfbf7;
		padding-left: 1rem;
	}

	.proj_idx {
		font-family: var(--font-display);
		font-size: 2.2rem;
		font-weight: 800;
		color: transparent;
		-webkit-text-stroke: 2px var(--color-gold);
		transition: -webkit-text-stroke-color 0.25s ease;
	}

	.project_row:hover .proj_idx {
		-webkit-text-stroke-color: var(--color-maroon);
	}

	.proj_main h4 {
		margin: 0;
		font-family: var(--font-heading);
		font-size: 1.05rem;
		font-weight: 800;
		color: var(--color-maroon-deep);
		line-height: 1.3;
	}

	.proj_leads {
		margin: 0.25rem 0 0;
		font-size: 0.88rem;
		color: #555;
	}

	.proj_meta {
		display: flex;
		flex-direction: column;
		align-items: flex-end;
		gap: 0.25rem;
		text-align: right;
	}

	.proj_area {
		font-family: var(--font-heading);
		font-size: 0.72rem;
		font-weight: 800;
		letter-spacing: 0.08em;
		text-transform: uppercase;
		color: var(--color-maroon);
		background: #fcfbf7;
		border: 1px solid rgba(212, 155, 29, 0.4);
		padding: 0.2rem 0.6rem;
		border-radius: 999px;
	}

	.proj_meta time {
		font-size: 0.85rem;
		font-weight: 700;
		color: #444;
	}

	/* ── Global Recognition: Planning & QA Inspired Card Grid ── */
	.impact_ledger {
		width: min(100%, 1444px);
		margin: 0 auto;
		padding-top: clamp(1rem, 2vw, 1.5rem);
	}

	.impact_ledger .sub_heading {
		margin-bottom: clamp(1.5rem, 2.5vw, 2rem);
	}

	.recognition_grid {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1.15fr)) minmax(0, 0.85fr);
		gap: clamp(1.25rem, 2vw, 1.75rem);
		align-items: stretch;
	}

	.rec_card {
		border-radius: 22px;
		padding: clamp(1.5rem, 2.2vw, 2.1rem);
		box-sizing: border-box;
		transition:
			transform 0.35s var(--ease),
			box-shadow 0.35s var(--ease);
	}

	.rec_card:hover {
		transform: translateY(-4px);
	}

	.rec_card_light {
		background: #ffffff;
		border: 1.5px solid rgba(212, 155, 29, 0.55);
		box-shadow: 0 12px 28px rgba(33, 0, 0, 0.06);
		display: flex;
		flex-direction: column;
	}

	.rec_card_light:hover {
		box-shadow: 0 18px 36px rgba(140, 15, 19, 0.1);
	}

	.rec_card_top {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
		margin-bottom: 0.85rem;
	}

	.rec_badge {
		font-family: var(--font-heading);
		font-size: 0.72rem;
		font-weight: 800;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: #9e6304;
		background: rgba(250, 197, 73, 0.22);
		padding: 0.3rem 0.65rem;
		border-radius: 8px;
	}

	.rec_hero_stat {
		font-family: var(--font-heading);
		font-size: clamp(2.1rem, 3.2vw, 2.9rem);
		font-weight: 800;
		line-height: 1;
		color: var(--color-maroon);
		font-variant-numeric: tabular-nums;
		transition: transform 0.35s var(--spring);
	}

	.rec_card:hover .rec_hero_stat {
		transform: translateY(-2px) scale(1.03);
	}

	.rec_card_title {
		margin: 0;
		font-family: var(--font-heading);
		font-size: clamp(1.15rem, 1.45vw, 1.4rem);
		font-weight: 800;
		color: #b37206;
		line-height: 1.25;
	}

	.rec_card_sub {
		margin: 0.35rem 0 0;
		font-size: 0.9rem;
		font-weight: 600;
		color: #4a433d;
	}

	.rec_rule {
		border: 0;
		border-top: 1px solid rgba(0, 0, 0, 0.1);
		margin: 1rem 0;
	}

	.rec_card_body {
		margin: 0;
		font-size: 0.94rem;
		line-height: 1.55;
		color: #242424;
	}

	.rec_mini_grid {
		margin-top: auto;
		padding-top: 1.25rem;
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 0.75rem;
	}

	.rec_mini_tile {
		border-radius: 14px;
		padding: 0.95rem 1rem;
		background: linear-gradient(145deg, #210000 0%, #6e0b0e 65%, #941518 100%);
		color: #ffffff;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		transition:
			transform 0.35s var(--spring),
			box-shadow 0.35s var(--ease);
	}

	.rec_card_light:hover .rec_mini_tile {
		transform: translateY(-2px);
		box-shadow: 0 8px 18px rgba(33, 0, 0, 0.14);
	}

	.rec_mini_tile strong {
		font-family: var(--font-heading);
		font-size: 1.15rem;
		font-weight: 800;
		color: var(--color-gold-bright);
	}

	.rec_mini_tile span {
		font-size: 0.8rem;
		color: rgba(255, 255, 255, 0.86);
	}

	.rec_track_list {
		margin-top: auto;
		padding-top: 1.25rem;
		display: grid;
		gap: 0.85rem;
	}

	.rec_track_row {
		display: grid;
		gap: 0.35rem;
	}

	.rec_track_row span {
		font-family: var(--font-heading);
		font-size: 0.72rem;
		font-weight: 800;
		letter-spacing: 0.08em;
		color: #210000;
	}

	.rec_meter {
		height: 6px;
		border-radius: 999px;
		background: rgba(212, 155, 29, 0.2);
		overflow: hidden;
	}

	.rec_meter span {
		display: block;
		width: var(--meter-fill, 100%);
		height: 100%;
		border-radius: 999px;
		background: linear-gradient(90deg, #ca8106, #fac549);
		transform-origin: left center;
		transition:
			transform 0.75s var(--ease),
			filter 0.3s ease;
	}

	.rec_card_light:hover .rec_meter span {
		filter: brightness(1.08);
	}

	.rec_side_stack {
		display: flex;
		flex-direction: column;
		gap: clamp(1rem, 1.5vw, 1.25rem);
	}

	.rec_card_maroon {
		background: linear-gradient(145deg, #1a0000 0%, #680a0d 62%, #941518 100%);
		color: #ffffff;
		flex: 1 1 auto;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		box-shadow: 0 14px 30px rgba(33, 0, 0, 0.16);
	}

	.rec_kicker_light {
		font-size: 0.78rem;
		font-weight: 600;
		letter-spacing: 0.08em;
		color: rgba(255, 255, 255, 0.82);
	}

	.rec_side_stat {
		font-family: var(--font-heading);
		font-size: clamp(2.2rem, 3.2vw, 3rem);
		font-weight: 800;
		line-height: 1;
		color: var(--color-gold-bright);
		margin: 0.5rem 0;
		transition: transform 0.35s var(--spring);
	}

	.rec_card:hover .rec_side_stat {
		transform: translateY(-2px) scale(1.03);
	}

	.rec_side_title {
		margin: 0;
		font-family: var(--font-heading);
		font-size: 1.05rem;
		font-weight: 800;
		color: #ffffff;
	}

	.rec_side_body {
		margin: 0.45rem 0 0.9rem;
		font-size: 0.88rem;
		line-height: 1.5;
		color: rgba(255, 255, 255, 0.88);
	}

	.rec_tags {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
	}

	.rec_tags span {
		font-family: var(--font-heading);
		font-size: 0.72rem;
		font-weight: 800;
		padding: 0.25rem 0.55rem;
		border-radius: 6px;
		background: rgba(250, 197, 73, 0.22);
		color: var(--color-gold-bright);
		transition:
			transform 0.3s var(--spring),
			background-color 0.25s ease,
			color 0.25s ease;
	}

	.rec_tags span:hover {
		transform: translateY(-2px);
		background: var(--color-gold-bright);
		color: var(--color-maroon-deep);
	}

	.rec_card_gold {
		background: linear-gradient(145deg, #df9c16 0%, #f5be38 100%);
		color: #210000;
		box-shadow: 0 12px 26px rgba(212, 155, 29, 0.22);
	}

	.rec_gold_title {
		margin: 0;
		font-family: var(--font-heading);
		font-size: 1.2rem;
		font-weight: 800;
		color: #210000;
	}

	.rec_gold_body {
		margin: 0.45rem 0 0;
		font-size: 0.9rem;
		line-height: 1.48;
		font-weight: 500;
		color: #261400;
	}

	@media (prefers-reduced-motion: no-preference) {
		.recognition_grid:global(.reveal-pending) .rec_card,
		.recognition_grid:global(.reveal-pending) .rec_side_stack {
			opacity: 0;
			transform: translateY(18px);
		}

		.recognition_grid:global(.reveal-pending.is-revealed) .rec_card,
		.recognition_grid:global(.reveal-pending.is-revealed) .rec_side_stack {
			opacity: 1;
			transform: translateY(0);
			transition:
				opacity 0.55s ease,
				transform 0.65s var(--ease);
			transition-delay: calc(var(--rec-i, 0) * 110ms);
		}

		.recognition_grid:global(.reveal-pending) .rec_meter span {
			transform: scaleX(0);
		}

		.recognition_grid:global(.reveal-pending.is-revealed) .rec_meter span {
			transform: scaleX(1);
			transition: transform 0.8s var(--ease);
			transition-delay: calc(0.22s + var(--meter-i, 0) * 100ms);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.rec_card,
		.rec_side_stack,
		.rec_mini_tile,
		.rec_hero_stat,
		.rec_side_stat,
		.rec_meter span,
		.rec_tags span {
			transition: none !important;
			animation: none !important;
			transform: none !important;
		}
	}

	@media (max-width: 1180px) {
		.recognition_grid {
			grid-template-columns: 1fr;
		}
	}
	/* ── 5. Faculty Repository & Spines ── */
	.faculty_section {
		padding-top: 10rem;
		padding-bottom: 9.5rem;
	}

	.faculty_controls {
		width: min(100%, 1444px);
		margin: 0 auto 1rem;
		display: flex;
		align-items: center;
		justify-content: flex-end;
		gap: 0.75rem;
	}

	.faculty_nav_button {
		width: 2.5rem;
		height: 2.5rem;
		border-radius: 50%;
		border: 1.5px solid var(--color-gold);
		background: #fff;
		color: var(--color-maroon);
		display: grid;
		place-items: center;
		cursor: pointer;
		padding: 0;
		transition:
			background 0.22s ease,
			color 0.22s ease,
			transform 0.22s ease;
	}

	.faculty_nav_button:hover {
		background: var(--color-maroon);
		color: #fff;
	}

	.faculty_nav_button:focus-visible {
		outline: 2.5px solid var(--color-gold);
		outline-offset: 3px;
	}

	.faculty_repository {
		width: min(100%, 1444px);
		margin: 0 auto;
		display: flex;
		gap: 0.6rem;
		height: 600px;
		border-radius: 16px;
		overflow-x: auto;
		overflow-y: hidden;
		scrollbar-width: none;
	}

	.faculty_repository::-webkit-scrollbar {
		display: none;
	}

	.faculty_panel {
		position: relative;
		flex: 1 1 0;
		min-width: 5.5rem;
		height: 100%;
		border-radius: 16px;
		overflow: hidden;
		display: flex;
		box-sizing: border-box;
		border: 2px solid transparent;
		transition: flex-grow 0.7s cubic-bezier(0.22, 1, 0.36, 1);
	}

	.faculty_panel.is_open {
		flex-grow: 7.5;
		min-width: min(100%, 26rem);
		border-color: transparent;
		background: linear-gradient(0deg, #ca8106, #fac549) border-box;
	}

	.faculty_portrait {
		position: relative;
		flex: 0 0 100%;
		width: 100%;
		min-width: 0;
		height: 100%;
		border: 0;
		padding: 0;
		margin: 0;
		background: var(--color-maroon-deep);
		cursor: pointer;
		overflow: hidden;
		display: block;
		text-align: left;
		transition:
			flex-basis 0.7s cubic-bezier(0.22, 1, 0.36, 1),
			width 0.7s cubic-bezier(0.22, 1, 0.36, 1);
	}

	.faculty_panel.is_open .faculty_portrait {
		flex-basis: 40%;
		width: 40%;
	}

	.faculty_portrait img {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		object-fit: cover;
		object-position: var(--portrait-x) var(--portrait-y);
		display: block;
		filter: grayscale(1) sepia(0.35);
		transition: filter 0.7s cubic-bezier(0.22, 1, 0.36, 1);
	}

	@media (max-width: 540px) {
		.faculty_panel.is_open .faculty_portrait img {
			object-position: var(--portrait-x) 7%;
		}
	}

	.faculty_portrait_symbol {
		position: absolute;
		inset: 0;
		display: grid;
		place-items: center;
		color: var(--c-gold-light);
	}

	.faculty_portrait_symbol :global(svg) {
		width: min(55%, 100px);
		height: auto;
	}

	.faculty_portrait_gradient {
		position: absolute;
		inset: 0;
		background: linear-gradient(180deg, rgba(148, 21, 24, 0.78) 0%, rgba(33, 0, 0, 0.94) 100%);
		pointer-events: none;
		transition: opacity 0.7s cubic-bezier(0.22, 1, 0.36, 1);
	}

	.faculty_portrait_name {
		position: absolute;
		left: 50%;
		bottom: 1.25rem;
		transform: translateX(-50%) rotate(180deg);
		writing-mode: vertical-rl;
		font-family: var(--font-heading);
		font-size: 0.8rem;
		font-weight: 700;
		letter-spacing: 0.22em;
		text-transform: uppercase;
		color: #fff;
		white-space: nowrap;
		pointer-events: none;
		transition: opacity 0.55s ease;
	}

	.faculty_portrait_count {
		position: absolute;
		left: 1.1rem;
		bottom: 1.1rem;
		display: flex;
		align-items: baseline;
		gap: 0.6rem;
		color: var(--color-gold-bright);
		opacity: 0;
		pointer-events: none;
		transition: opacity 0.55s ease 0.3s;
	}

	.faculty_portrait_count strong {
		font-family: var(--font-heading);
		font-size: 2.6rem;
		font-weight: 800;
		line-height: 1;
	}

	.faculty_portrait_count > span {
		font-family: var(--font-body);
		font-size: 0.62rem;
		font-weight: 700;
		letter-spacing: 0.14em;
		line-height: 1.3;
		text-transform: uppercase;
		color: #fff;
	}

	.faculty_panel.is_open .faculty_portrait img {
		filter: none;
	}

	.faculty_panel.is_open .faculty_portrait_gradient {
		opacity: 0;
	}

	.faculty_panel.is_open .faculty_portrait_name {
		opacity: 0;
	}

	.faculty_panel.is_open .faculty_portrait_count {
		opacity: 1;
	}

	.faculty_page {
		flex: 1 1 60%;
		width: 60%;
		min-width: 0;
		flex-shrink: 1;
		height: 100%;
		box-sizing: border-box;
		background: #fcfbf7;
		padding: 1.75rem 1.9rem;
		display: flex;
		flex-direction: column;
		overflow-y: auto;
		opacity: 0;
		transform: translateX(12%);
		pointer-events: none;
		transition:
			opacity 0.55s ease 0.25s,
			transform 0.7s cubic-bezier(0.22, 1, 0.36, 1) 0.25s;
	}

	.faculty_panel.is_open .faculty_page {
		opacity: 1;
		transform: translateX(0);
		pointer-events: auto;
	}

	.faculty_portrait:focus-visible,
	.faculty_page:focus-visible {
		outline: 2px solid var(--c-gold-dark);
		outline-offset: -4px;
	}

	.faculty_page_name {
		font-family: var(--font-heading);
		font-size: 1.55rem;
		font-weight: 800;
		line-height: 1.2;
		color: var(--color-maroon);
		margin-top: 0.5rem;
	}

	.faculty_publications {
		list-style: none;
		margin: 1.1rem 0 0;
		padding: 0.4rem 0 0;
		border-top: 1.5px solid var(--color-gold);
		flex: 1 0 auto;
	}

	.faculty_record {
		padding: 0.7rem 0;
		font-family: var(--font-body);
	}

	.faculty_record + .faculty_record {
		border-top: 1px solid rgba(0, 0, 0, 0.08);
	}

	.faculty_record_meta {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.3rem 0.6rem;
		margin: 0 0 0.3rem;
	}

	.faculty_record_year {
		font-family: var(--font-heading);
		font-size: 0.95rem;
		font-weight: 800;
		line-height: 1.2;
		color: var(--color-maroon);
		font-variant-numeric: tabular-nums;
	}

	.faculty_record_title {
		margin: 0;
		font-size: 0.93rem;
		font-weight: 500;
		line-height: 1.45;
		color: #1f1a1a;
		text-wrap: pretty;
	}

	.faculty_record_publication {
		display: inline-block;
		margin-top: 0.35rem;
		font-size: 0.85rem;
		line-height: 1.4;
		color: var(--color-maroon);
		text-decoration: underline;
		text-underline-offset: 0.15em;
	}

	.faculty_record_status {
		display: inline-block;
		padding: 0.12rem 0.55rem;
		border: 1px solid;
		border-radius: 999px;
		font-size: 0.7rem;
		font-weight: 700;
		letter-spacing: 0.06em;
		line-height: 1.4;
		text-transform: uppercase;
		white-space: nowrap;
	}

	.faculty_record_status.tone_published {
		border-color: #e0a93a;
		background: rgba(250, 197, 73, 0.2);
		color: #6b3f00;
	}

	.faculty_record_status.tone_presented {
		border-color: rgba(148, 21, 24, 0.35);
		background: rgba(148, 21, 24, 0.07);
		color: var(--c-maroon);
	}

	.faculty_record_status.tone_pending {
		border-color: #b9b2a6;
		border-style: dashed;
		background: transparent;
		color: #57514a;
	}

	.research_spines {
		--spines-h: clamp(14rem, 30vw, 28rem);
		width: min(100%, 1444px);
		margin: clamp(2.5rem, 5vw, 4.5rem) auto 0;
		box-sizing: border-box;
		display: grid;
		grid-template-columns: minmax(12rem, 16rem) minmax(0, 1fr);
		gap: clamp(1.5rem, 3vw, 2.5rem) clamp(1.5rem, 4vw, 4rem);
		align-items: end;
		padding: clamp(1.75rem, 3vw, 2.5rem) clamp(1.5rem, 3.5vw, 3rem);
		border: 1px solid rgba(140, 15, 19, 0.18);
		border-radius: 16px;
		background: #fcfbf7;
		font-family: var(--font-body);
		font-variant-numeric: tabular-nums;
	}

	.visually_hidden {
		position: absolute;
		width: 1px;
		height: 1px;
		margin: -1px;
		padding: 0;
		overflow: hidden;
		clip-path: inset(50%);
		white-space: nowrap;
		border: 0;
	}

	.spines_summary {
		grid-column: 1 / -1;
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		gap: 0.35rem 1.25rem;
		padding-bottom: clamp(1rem, 2vw, 1.5rem);
		border-bottom: 1.5px solid var(--color-gold);
	}

	.spines_title {
		font-family: var(--font-heading);
		font-size: clamp(1.6rem, 2.6vw, 2.5rem);
		font-weight: 800;
		line-height: 1.2;
		color: var(--color-maroon);
		scroll-margin-top: 7rem;
	}

	.spines_span {
		color: var(--c-maroon);
		font-size: clamp(0.95rem, 1.3vw, 1.2rem);
		font-weight: 700;
		letter-spacing: 0.08em;
	}

	.spines_totals {
		display: grid;
		gap: 0.9rem;
		margin: 0;
	}

	.spines_total {
		display: flex;
		align-items: center;
		gap: 0.75rem;
	}

	.spines_total::before {
		content: '';
		flex: 0 0 0.7rem;
		height: 2.6rem;
		border-radius: 4px;
		background: var(--spine-fill);
	}

	.spines_total dd {
		margin: 0;
		min-width: 2ch;
		font-family: var(--font-heading);
		font-size: 2.6rem;
		font-weight: 800;
		line-height: 1;
		color: var(--color-maroon);
	}

	.spines_total dt {
		font-size: 0.68rem;
		font-weight: 700;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: #2c2c2c;
	}

	.is_publication {
		--spine-fill: linear-gradient(0deg, #ca8106, #fac549);
	}

	.is_presentation {
		--spine-fill: linear-gradient(180deg, #941518 0%, #3a0505 100%);
	}

	.spines_chart {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		align-items: flex-end;
		gap: 0.6rem;
	}

	.spine_column {
		flex: 1 1 0;
		min-width: 0;
		display: grid;
		grid-template-areas: 'total' 'spine' 'year';
		justify-items: stretch;
		text-align: center;
	}

	.spine_total {
		grid-area: total;
		margin-bottom: 0.45rem;
		font-family: var(--font-heading);
		font-size: clamp(1rem, 1.8vw, 1.5rem);
		font-weight: 800;
		line-height: 1;
		color: var(--color-maroon);
	}

	.spine {
		grid-area: spine;
		display: flex;
		flex-direction: column;
		height: calc(var(--spines-h) * var(--spine-share));
		border-radius: 16px;
		overflow: hidden;
		transform-origin: bottom center;
		box-shadow: 0 0 0 0 transparent;
		transition:
			transform 0.35s cubic-bezier(0.22, 1, 0.36, 1),
			box-shadow 0.35s ease;
	}

	.spine_segment {
		flex: 1 1 0;
		display: flex;
		justify-content: center;
		padding-top: 0.55rem;
		background: var(--spine-fill);
	}

	.spine_segment + .spine_segment {
		border-top: 2px solid #fcfbf7;
	}

	.spine_segment strong {
		font-family: var(--font-heading);
		font-size: clamp(0.8rem, 1.3vw, 1.1rem);
		font-weight: 800;
		line-height: 1;
	}

	.spine_segment.is_publication strong {
		color: var(--color-maroon-deep);
	}

	.spine_segment.is_presentation strong {
		color: var(--color-gold-bright);
	}

	.spine_year {
		grid-area: year;
		padding-top: 0.7rem;
		font-family: var(--font-heading);
		font-size: clamp(0.72rem, 1.1vw, 0.85rem);
		font-weight: 700;
		letter-spacing: 0.16em;
		color: var(--color-maroon);
	}

	@media (hover: hover) {
		.spine_column:hover .spine {
			transform: translateY(-6px);
			box-shadow: 0 0 0 2px #fac549;
		}
	}

	.award_strip {
		width: min(100%, 1444px);
		margin: 2.5rem auto 0;
		padding: 1.25rem 1.5rem;
		box-sizing: border-box;
		border-left: 3px solid var(--color-gold);
		background: #fcfbf7;
		display: flex;
		align-items: center;
		gap: 1rem;
		font-family: var(--font-body);
		font-size: 0.98rem;
		color: #242424;
		transition:
			transform 0.3s var(--ease),
			border-left-color 0.3s ease;
	}

	.award_strip:hover {
		transform: translateX(4px);
		border-left-color: var(--color-maroon);
	}

	.award_strip :global(svg) {
		flex-shrink: 0;
		color: var(--color-maroon);
	}

	.award_strip strong {
		color: var(--color-maroon);
	}

	@media (max-width: 920px) {
		.governance_hub,
		.telemetry_visuals,
		.recognition_ledger,
		.research_spines {
			grid-template-columns: 1fr;
		}

		.recognition_stat,
		.recognition_stat:first-child {
			padding: 1.35rem 0;
		}

		.recognition_stat + .recognition_stat {
			border-left: 0;
			border-top: 1px solid rgba(140, 15, 19, 0.14);
		}

		.recognition_stat::after {
			left: 0;
			right: 0;
		}

		.agenda_story {
			grid-template-columns: 1fr;
		}

		.agenda_stage {
			display: none;
		}

		.agenda_chapter {
			min-height: 0;
			padding-block: 24px;
			opacity: 1;
			border-inline-start-color: var(--color-gold);
		}

		.spines_totals {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.faculty_controls {
			width: 100%;
			padding: 0 0.25rem;
			box-sizing: border-box;
		}

		.faculty_repository {
			width: 100%;
			flex-direction: column;
			height: auto;
			max-height: 44rem;
			gap: 0.6rem;
			overflow-x: hidden;
			overflow-y: auto;
			padding-bottom: 0.5rem;
		}

		.faculty_panel {
			flex: 0 0 4.5rem;
			width: 100%;
			min-width: 100%;
			height: 4.5rem;
			flex-direction: column;
			transition: flex-basis 0.7s cubic-bezier(0.22, 1, 0.36, 1);
		}

		.faculty_panel.is_open {
			flex-basis: 36rem;
			height: 36rem;
			min-width: 100%;
		}

		.faculty_panel.is_open .faculty_portrait {
			flex-basis: 17rem;
			width: 100%;
			height: 17rem;
		}

		.faculty_portrait_name {
			writing-mode: horizontal-tb;
			left: 1rem;
			right: 1rem;
			bottom: 0.9rem;
			transform: none;
			text-align: center;
			white-space: normal;
		}

		.faculty_portrait_count {
			left: 1rem;
			bottom: 0.9rem;
		}

		.faculty_page {
			width: 100%;
			flex: 1 1 auto;
			height: 19rem;
			padding: 1.25rem 1.1rem;
		}
	}

	@media (max-width: 760px) {
		.feature_figures {
			grid-template-columns: minmax(0, 1fr);
		}

		.feature_figure,
		.feature_figure:first-child {
			padding: 1.25rem 0;
		}

		.feature_figure + .feature_figure {
			border-left: 0;
			border-top: 1px solid rgba(140, 15, 19, 0.14);
		}

		.feature_indexation {
			grid-template-columns: minmax(0, 1fr);
			padding-inline: clamp(0.7rem, 3.5vw, 1.25rem);
		}

		.indexation_year {
			letter-spacing: 0;
		}

		.project_row {
			grid-template-columns: auto minmax(0, 1fr);
		}

		.proj_meta {
			grid-column: 2;
			align-items: flex-start;
			text-align: left;
		}

		.research_spines {
			--spines-h: 14rem;
			padding: 1.4rem 1rem 2.5rem;
		}

		.spines_title {
			font-size: 1.6rem;
		}

		.spines_chart {
			gap: 0.35rem;
		}

		.spine {
			border-radius: 10px;
		}

		.spines_total {
			display: grid;
			grid-template-columns: auto minmax(0, 1fr);
			column-gap: 0.6rem;
			row-gap: 0.3rem;
		}

		.spines_total::before {
			grid-row: span 2;
			height: 100%;
		}

		.spines_total dd,
		.spines_total dt {
			grid-column: 2;
		}

		.spines_total dd {
			font-size: 2rem;
		}

		.spine_year {
			letter-spacing: 0.02em;
		}

		.content_section {
			padding: 4rem 1.25rem 2.5rem;
		}

		.section_header {
			gap: 1rem;
			align-items: flex-start;
		}

		.section_header :global(.t_eyebrow) {
			font-size: 1rem;
			letter-spacing: 0.2em;
		}

		.section_divider {
			margin: 1.75rem 0 3rem;
		}

		.productivity_section,
		.agenda_section,
		.pipeline_section {
			padding-top: 5.5rem;
		}

		.faculty_section {
			padding-top: 5rem;
			padding-bottom: 5rem;
		}
	}

	@media (max-width: 1180px) {
		.content_section {
			padding-left: 4rem;
			padding-right: 4rem;
		}
	}

	@media (forced-colors: active) {
		.spine_segment,
		.spines_total::before {
			forced-color-adjust: none;
			background: CanvasText;
			color: Canvas;
		}

		.spine_segment.is_publication,
		.spines_total.is_publication::before {
			background: Canvas;
			border: 1px solid CanvasText;
		}

		.spine_segment strong {
			color: inherit !important;
		}

		.spine_segment.is_publication strong {
			color: CanvasText !important;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.feature_figure::after,
		.feature_figure_value,
		.recognition_stat::after,
		.recognition_metric,
		.indexation_bar,
		.indexation_column,
		.indexation_value,
		.faculty_nav_button,
		.faculty_panel,
		.faculty_portrait,
		.faculty_portrait img,
		.faculty_portrait_gradient,
		.faculty_portrait_name,
		.faculty_portrait_count,
		.faculty_page,
		.spine,
		.spectrum_fill,
		.cadence_fill,
		.cadence_count,
		.project_row,
		.proj_idx,
		.agenda_chapter,
		.ladder_bar,
		.cycle_node,
		.award_strip {
			transition: none !important;
			animation: none !important;
			transform: none !important;
		}
	}

	@media (prefers-reduced-motion: no-preference) {
		.hero_bg {
			animation: hero-backdrop-in 1.2s ease-out;
		}

		.hero_content {
			animation: hero-title-in 1s cubic-bezier(0.16, 1, 0.3, 1);
		}

		.reveal_surface:global(.reveal-pending) {
			opacity: 0;
			translate: 0 18px;
		}

		.reveal_surface:global(.reveal-pending.is-revealed) {
			opacity: 1;
			translate: 0 0;
			animation: research-surface-in 0.6s cubic-bezier(0.16, 1, 0.3, 1);
		}

		.project_row.reveal_row:global(.reveal-pending) {
			opacity: 0;
			translate: 0 14px;
			transition:
				opacity 0.45s ease,
				translate 0.55s var(--ease),
				background 0.25s ease,
				padding-left 0.35s var(--ease);
			transition-delay: calc(var(--d, 0) * 55ms);
		}

		.project_row.reveal_row:global(.is-revealed) {
			opacity: 1;
			translate: 0 0;
		}

		.telemetry_band:global(.reveal-pending) .spectrum_fill {
			transform: scaleX(0);
		}

		.telemetry_band:global(.is-revealed) .spectrum_fill {
			transform: scaleX(1);
			transition-delay: calc(var(--d, 0) * 90ms);
		}

		.telemetry_band:global(.reveal-pending) .cadence_fill {
			transform: scaleY(0);
		}

		.telemetry_band:global(.is-revealed) .cadence_fill {
			transform: scaleY(1);
			transition-delay: calc(var(--d, 0) * 110ms);
		}

		.feature_intro:global(.reveal-pending) > * {
			opacity: 0;
		}

		.feature_intro:global(.reveal-pending.is-revealed) > * {
			opacity: 1;
			animation: metric-in 0.7s cubic-bezier(0.22, 1, 0.36, 1) backwards;
		}

		.feature_intro:global(.reveal-pending.is-revealed) > :nth-child(2) {
			animation-delay: 0.12s;
		}

		.feature_figures:global(.reveal-pending) .feature_figure {
			opacity: 0;
		}

		.feature_figures:global(.reveal-pending.is-revealed) .feature_figure {
			opacity: 1;
			animation: metric-in 0.6s cubic-bezier(0.22, 1, 0.36, 1) backwards;
			animation-delay: calc(var(--figure-index) * 0.12s);
		}

		.recognition_ledger:global(.reveal-pending) .recognition_stat {
			opacity: 0;
		}

		.recognition_ledger:global(.reveal-pending.is-revealed) .recognition_stat {
			opacity: 1;
			animation: metric-in 0.65s cubic-bezier(0.22, 1, 0.36, 1) backwards;
			animation-delay: calc(var(--rec-index) * 0.12s);
		}

		.indexation_bars:global(.reveal-pending) .indexation_column {
			transform: scaleY(0);
		}

		.indexation_bars:global(.reveal-pending.is-revealed) .indexation_column {
			transform: none;
			animation: spine-rise 0.7s cubic-bezier(0.22, 1, 0.36, 1) backwards;
			animation-delay: calc(var(--bar-index) * 60ms);
		}

		.research_spines:global(.reveal-pending) .spine {
			transform: scaleY(0);
		}

		.research_spines:global(.reveal-pending.is-revealed) .spine {
			transform: none;
			animation: spine-rise 0.7s cubic-bezier(0.22, 1, 0.36, 1) backwards;
			animation-delay: calc(var(--spine-index) * 70ms);
		}
	}

	@keyframes research-surface-in {
		from {
			opacity: 0.75;
			transform: translateY(8px);
		}
	}

	@keyframes metric-in {
		from {
			opacity: 0;
			transform: translateY(12px);
		}
	}

	@keyframes spine-rise {
		from {
			transform: scaleY(0);
		}
	}
</style>
