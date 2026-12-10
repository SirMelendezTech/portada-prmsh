<script lang="ts">
	/**
	 * Steps through the same direct message on Meshtastic and MeshCore.
	 * Motion only happens in response to the buttons. Every step's meaning
	 * is carried by the text captions (announced via aria-live); the SVGs
	 * are decorative.
	 */
	import type { Driver } from 'driver.js';
	// Static on purpose: Astro drops CSS that an island pulls in with a
	// dynamic import() (the file is referenced but never emitted), so the
	// stylesheet ships with the page and only the JS waits for the click.
	import 'driver.js/dist/driver.css';

	type Step = { mt: string; mc: string };
	type TourText = { title: string; body: string };
	type Tour = {
		start: string;
		close: string;
		prev: string;
		next: string;
		done: string;
		progress: string;
		controls: TourText;
		legend: TourText;
		steps: TourText[];
	};
	type Props = {
		steps: Step[];
		labels: {
			prev: string;
			next: string;
			reset: string;
			stepOf: string;
			legendClient: string;
			legendCompanion: string;
			legendRepeater: string;
			legendTx: string;
			legendQuiet: string;
		};
		tour: Tour;
	};

	let { steps, labels, tour }: Props = $props();
	let i = $state(0);
	const total = $derived(steps.length);

	// Seven radios along a ridge; 2 and 4 sit on high ground.
	const X = [40, 120, 200, 280, 360, 440, 520];
	const Y = [104, 96, 58, 92, 48, 94, 104];
	const NAMES = ['A', '1', '2', '3', '4', '5', 'B'];
	const terrain =
		'M0 124 C40 120 80 112 120 108 C160 104 175 66 200 66 C225 66 240 104 280 104 C320 104 335 56 360 56 C385 56 400 102 440 104 C480 106 520 116 560 120 L560 150 L0 150 Z';

	type Lane = {
		tx: number[][];
		edges: [number, number][][];
		/** Nodes that heard the packet but stay quiet (could have relayed). */
		quiet: number[][];
		kind: ('client' | 'companion' | 'repeater')[];
	};

	const common = {
		tx: [[0], [2], [4], [0, 2, 4]],
		edges: [
			[
				[0, 1],
				[0, 2],
			],
			[
				[2, 1],
				[2, 3],
				[2, 4],
			],
			[
				[4, 3],
				[4, 5],
				[4, 6],
			],
			[
				[0, 2],
				[2, 4],
				[4, 6],
			],
		] as [number, number][][],
	};

	const lanes: { id: 'mt' | 'mc'; name: string; lane: Lane }[] = [
		{
			id: 'mt',
			name: 'Meshtastic',
			lane: {
				...common,
				quiet: [[], [1], [3], []],
				kind: ['client', 'client', 'client', 'client', 'client', 'client', 'client'],
			},
		},
		{
			id: 'mc',
			name: 'MeshCore',
			lane: {
				...common,
				quiet: [[], [], [], []],
				kind: [
					'companion',
					'companion',
					'repeater',
					'companion',
					'repeater',
					'companion',
					'companion',
				],
			},
		},
	];

	const reached = (step: number) => step >= 2;

	/*
	 * Guided tour (driver.js). Opens by itself once per browser, when the
	 * stepper has stayed mostly in view for a moment (AUTO_DELAY); the
	 * button replays it any time. It drives `i` itself, so the stepper's own
	 * buttons are blocked while it runs. Scrolling stays free: if the reader
	 * scrolls the stepper out of view, the tour closes. On any other close,
	 * focus returns to the tour button.
	 */
	const SEEN_KEY = 'prmsh:routing-tour-seen';
	const AUTO_RATIO = 0.6;
	const AUTO_DELAY = 700;

	let rootEl: HTMLElement;
	let controlsEl: HTMLElement;
	let lanesEl: HTMLElement;
	let legendEl: HTMLElement;
	let tourBtn: HTMLButtonElement;
	let tourOpen = $state(false);
	let active: Driver | undefined;
	let closedByScroll = false;

	const seen = () => {
		try {
			return localStorage.getItem(SEEN_KEY) === '1';
		} catch {
			return false;
		}
	};
	const markSeen = () => {
		try {
			localStorage.setItem(SEEN_KEY, '1');
		} catch {
			// Storage blocked: the tour may offer itself again next visit.
		}
	};

	async function startTour() {
		if (tourOpen) return;
		tourOpen = true;
		markSeen();
		let driver: typeof import('driver.js').driver;
		try {
			({ driver } = await import('driver.js'));
		} catch {
			// Chunk failed to load (offline, stale deploy): leave the button usable.
			tourOpen = false;
			return;
		}
		const still = matchMedia('(prefers-reduced-motion: reduce)').matches;
		const card = (t: TourText) => ({ title: t.title, description: t.body });

		active = driver({
			popoverClass: 'prmsh-tour',
			animate: !still,
			smoothScroll: !still,
			overlayColor: '#0b0d0c',
			overlayOpacity: 0.78,
			stagePadding: 10,
			stageRadius: 2,
			popoverOffset: 14,
			allowScroll: true,
			disableActiveInteraction: true,
			showProgress: true,
			progressText: tour.progress,
			nextBtnText: tour.next,
			prevBtnText: tour.prev,
			doneBtnText: tour.done,
			closeBtnLabel: tour.close,
			steps: [
				{
					element: controlsEl,
					popover: { ...card(tour.controls), side: 'bottom', align: 'end' },
					onHighlightStarted: () => (i = 0),
				},
				{
					element: legendEl,
					popover: { ...card(tour.legend), side: 'top', align: 'start' },
				},
				...tour.steps.map((t, n) => ({
					element: lanesEl,
					popover: { ...card(t), side: 'top' as const, align: 'center' as const },
					onHighlightStarted: () => (i = n),
				})),
			],
			onDestroyed: () => {
				active = undefined;
				tourOpen = false;
				if (closedByScroll) closedByScroll = false;
				else tourBtn?.focus({ preventScroll: true });
			},
		});
		active.drive();
	}

	$effect(() => {
		let timer: ReturnType<typeof setTimeout> | undefined;
		const io = new IntersectionObserver(
			([entry]) => {
				clearTimeout(timer);
				if (active && !entry.isIntersecting) {
					closedByScroll = true;
					active.destroy();
					return;
				}
				// On short screens the stepper is taller than the viewport, so
				// compare against whichever is smaller.
				const enough =
					entry.intersectionRect.height >=
					AUTO_RATIO * Math.min(entry.boundingClientRect.height, innerHeight);
				if (enough && !tourOpen && !seen()) {
					timer = setTimeout(startTour, AUTO_DELAY);
				}
			},
			{ threshold: [0, 0.2, 0.4, AUTO_RATIO, 0.8, 1] },
		);
		io.observe(rootEl);
		return () => {
			clearTimeout(timer);
			io.disconnect();
			active?.destroy();
		};
	});
	const stepLabel = $derived(
		labels.stepOf.replace('{n}', String(i + 1)).replace('{total}', String(total)),
	);
</script>

<div class="stepper" bind:this={rootEl}>
	<div class="stepper__controls" bind:this={controlsEl}>
		<div class="stepper__lead">
			<p class="stepper__count mono" aria-hidden="true">{stepLabel}</p>
			<button
				type="button"
				class="tour-btn"
				bind:this={tourBtn}
				onclick={startTour}
				aria-expanded={tourOpen}
			>
				<svg viewBox="0 0 16 16" aria-hidden="true" focusable="false">
					<circle cx="3" cy="12" r="2" />
					<circle cx="8" cy="5" r="2" />
					<circle cx="13" cy="10" r="2" />
					<path d="M4.4 10.6 6.6 6.6M9.6 6.2l1.9 2.6" />
				</svg>
				{tour.start}
			</button>
		</div>
		<div class="stepper__buttons">
			<button
				type="button"
				class="btn btn--secondary"
				onclick={() => (i = 0)}
				aria-disabled={i === 0}
			>
				{labels.reset}
			</button>
			<button
				type="button"
				class="btn btn--secondary"
				onclick={() => (i = Math.max(0, i - 1))}
				aria-disabled={i === 0}
			>
				{labels.prev}
			</button>
			<button
				type="button"
				class="btn btn--primary"
				onclick={() => (i = Math.min(total - 1, i + 1))}
				aria-disabled={i === total - 1}
			>
				{labels.next}
			</button>
		</div>
	</div>

	<div class="lanes" aria-live="polite" bind:this={lanesEl}>
		<p class="visually-hidden">{stepLabel}</p>
		{#each lanes as { id, name, lane } (id)}
			<figure class="lane lane--{id}">
				<figcaption>
					<span class="lane__name">{name}</span>
					<span class="lane__text">{steps[i][id]}</span>
				</figcaption>
				<svg viewBox="0 0 560 150" aria-hidden="true" focusable="false">
					<path d={terrain} class="terrain" />
					{#each lane.edges[i] as [a, b] (`${a}-${b}`)}
						<line x1={X[a]} y1={Y[a]} x2={X[b]} y2={Y[b]} class="edge" />
					{/each}
					{#each X as x, n (n)}
						{@const isTx = lane.tx[i].includes(n)}
						{@const isQuiet = lane.quiet[i].includes(n)}
						{@const kind = lane.kind[n]}
						<g
							class="node node--{kind}"
							class:is-tx={isTx}
							class:is-quiet={isQuiet}
							class:is-dest={n === 6 && reached(i)}
						>
							{#if isTx}
								<circle cx={x} cy={Y[n]} r="20" class="halo" />
							{/if}
							{#if kind === 'repeater'}
								<rect x={x - 10} y={Y[n] - 10} width="20" height="20" class="shape" />
							{:else}
								<circle cx={x} cy={Y[n]} r={kind === 'companion' ? 7 : 10} class="shape" />
							{/if}
							<text {x} y={Y[n] - 16} text-anchor="middle">{NAMES[n]}</text>
						</g>
					{/each}
				</svg>
			</figure>
		{/each}
	</div>

	<ul class="legend mono" bind:this={legendEl}>
		<li><span class="key key--client" aria-hidden="true"></span>{labels.legendClient}</li>
		<li><span class="key key--companion" aria-hidden="true"></span>{labels.legendCompanion}</li>
		<li><span class="key key--repeater" aria-hidden="true"></span>{labels.legendRepeater}</li>
		<li><span class="key key--tx" aria-hidden="true"></span>{labels.legendTx}</li>
		<li><span class="key key--quiet" aria-hidden="true"></span>{labels.legendQuiet}</li>
	</ul>
</div>

<style>
	.stepper {
		display: grid;
		gap: var(--s-5);
	}

	.stepper__controls {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: var(--s-3) var(--s-5);
	}

	.stepper__lead {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: var(--s-2) var(--s-4);
	}

	.stepper__count {
		color: var(--c-text-2);
	}

	/* Quiet, secondary to the step buttons: an offer, not a call to action. */
	.tour-btn {
		display: inline-flex;
		align-items: center;
		gap: var(--s-2);
		min-height: 44px;
		padding: 0 var(--s-1);
		border: 0;
		background: none;
		color: var(--c-accent-2);
		font: inherit;
		font-size: var(--t-sm);
		text-decoration: underline;
		text-decoration-color: rgb(101 200 176 / 0.4);
		text-underline-offset: 0.3em;
		cursor: pointer;
		transition: text-decoration-color 160ms var(--ease-out);
	}

	.tour-btn:hover {
		text-decoration-color: currentColor;
	}

	.tour-btn svg {
		width: 1rem;
		height: 1rem;
		flex: none;
		fill: currentColor;
		stroke: currentColor;
		stroke-width: 1.25;
	}

	.stepper__buttons {
		display: flex;
		flex-wrap: wrap;
		gap: var(--s-2);
	}

	.stepper__buttons .btn {
		min-height: 44px;
		padding: 0.5rem 1rem;
		font-size: var(--t-sm);
		cursor: pointer;
	}

	.stepper__buttons .btn[aria-disabled='true'] {
		opacity: 0.45;
		cursor: not-allowed;
	}

	.lanes {
		display: grid;
		gap: var(--s-4);
	}

	@media (min-width: 64rem) {
		.lanes {
			grid-template-columns: 1fr 1fr;
		}
	}

	.lane {
		--tone: var(--c-accent);
		margin: 0;
		display: grid;
		gap: var(--s-3);
		padding: var(--s-4);
		border: 1px solid var(--c-border);
		border-top: 2px solid var(--tone);
		border-radius: var(--r-card);
		background: var(--c-surface);
	}

	.lane--mc {
		--tone: var(--c-accent-2);
	}

	figcaption {
		display: grid;
		gap: var(--s-1);
		min-height: 5.25rem;
	}

	.lane__name {
		font-family: var(--f-display);
		font-weight: 650;
		font-size: var(--t-lg);
	}

	.lane__text {
		color: var(--c-text-2);
		font-size: var(--t-sm);
	}

	svg {
		width: 100%;
		height: auto;
	}

	.terrain {
		fill: var(--c-surface-2);
	}

	.edge {
		stroke: var(--tone);
		stroke-width: 2;
		stroke-dasharray: 6 5;
		stroke-linecap: round;
	}

	.shape {
		fill: var(--c-bg);
		stroke: var(--c-text-2);
		stroke-width: 2;
		transition:
			fill 200ms var(--ease-out),
			stroke 200ms var(--ease-out);
	}

	.node--repeater .shape {
		stroke: var(--tone);
		stroke-width: 2.5;
	}

	.is-tx .shape {
		fill: var(--tone);
		stroke: var(--tone);
	}

	.halo {
		fill: none;
		stroke: var(--tone);
		stroke-width: 1.5;
		opacity: 0.6;
	}

	.is-quiet .shape {
		stroke-dasharray: 3 3;
		stroke: var(--c-text);
	}

	.is-dest .shape {
		stroke: var(--c-text);
		stroke-width: 3;
	}

	text {
		font-family: var(--f-mono);
		font-size: 15px;
		font-weight: 500;
		fill: var(--c-text);
	}

	.legend {
		display: flex;
		flex-wrap: wrap;
		gap: var(--s-2) var(--s-5);
		color: var(--c-text-2);
	}

	.legend li {
		display: inline-flex;
		align-items: center;
		gap: var(--s-2);
	}

	.key {
		display: inline-block;
		flex: none;
		border: 2px solid var(--c-text-2);
	}

	.key--client {
		width: 12px;
		height: 12px;
		border-radius: 50%;
	}

	.key--companion {
		width: 9px;
		height: 9px;
		border-radius: 50%;
	}

	.key--repeater {
		width: 11px;
		height: 11px;
		border-color: var(--c-accent-2);
	}

	.key--quiet {
		width: 12px;
		height: 12px;
		border-radius: 50%;
		border-style: dashed;
		border-color: var(--c-text);
	}

	.key--tx {
		width: 12px;
		height: 12px;
		border-radius: 50%;
		border-color: var(--c-accent);
		background: var(--c-accent);
	}

	/*
	 * Tour popover. driver.js mounts it outside this component and loads its
	 * own CSS later, so every rule doubles the class to win on specificity.
	 * The mesh-signal accent runs down the left edge, like a lane's top rule.
	 */
	:global(.driver-popover.prmsh-tour) {
		--driver-popover-font-family: var(--f-body);
		min-width: 0;
		width: min(22rem, calc(100vw - 2rem));
		max-width: none;
		padding: var(--s-5) var(--s-5) var(--s-4);
		color: var(--c-text);
		background: var(--c-surface-2);
		border: 1px solid var(--c-border-strong);
		border-left: 3px solid var(--c-accent);
		border-radius: var(--r-card);
		box-shadow: 0 18px 40px -12px rgb(0 0 0 / 0.7);
	}

	:global(.driver-popover.prmsh-tour .driver-popover-title) {
		padding-right: 2rem;
		font-family: var(--f-display);
		font-size: var(--t-lg);
		font-weight: 650;
		line-height: 1.25;
	}

	:global(.driver-popover.prmsh-tour .driver-popover-description) {
		margin-top: var(--s-2);
		color: var(--c-text-2);
		font-size: var(--t-sm);
		line-height: 1.55;
	}

	:global(.driver-popover.prmsh-tour .driver-popover-close-btn) {
		top: var(--s-2);
		right: var(--s-2);
		width: 44px;
		height: 44px;
		color: var(--c-text-2);
		font-size: 1.4rem;
		border-radius: var(--r-control);
	}

	:global(.driver-popover.prmsh-tour .driver-popover-close-btn:hover),
	:global(.driver-popover.prmsh-tour .driver-popover-close-btn:focus-visible) {
		color: var(--c-text);
	}

	:global(.driver-popover.prmsh-tour .driver-popover-footer) {
		gap: var(--s-3);
		margin-top: var(--s-5);
		padding-top: var(--s-3);
		border-top: 1px solid var(--c-border);
	}

	:global(.driver-popover.prmsh-tour .driver-popover-progress-text) {
		color: var(--c-text-2);
		font-family: var(--f-mono);
		font-size: var(--t-sm);
	}

	:global(.driver-popover.prmsh-tour .driver-popover-navigation-btns) {
		gap: var(--s-2);
	}

	:global(.driver-popover.prmsh-tour .driver-popover-navigation-btns button + button) {
		margin-inline-start: 0;
	}

	:global(.driver-popover.prmsh-tour .driver-popover-footer-btn) {
		min-height: 44px;
		padding: 0.5rem 1rem;
		color: var(--c-text);
		background: transparent;
		border: 1px solid var(--c-border-strong);
		border-radius: var(--r-control);
		font-family: var(--f-body);
		font-size: var(--t-sm);
		font-weight: 600;
		text-shadow: none;
		transition:
			background-color 160ms var(--ease-out),
			border-color 160ms var(--ease-out);
	}

	:global(.driver-popover.prmsh-tour .driver-popover-footer-btn:hover) {
		background: var(--c-surface);
		border-color: var(--c-text-2);
	}

	:global(.driver-popover.prmsh-tour .driver-popover-next-btn) {
		color: var(--c-on-accent);
		background: var(--c-accent);
		border-color: var(--c-accent);
	}

	:global(.driver-popover.prmsh-tour .driver-popover-next-btn:hover) {
		background: var(--c-accent);
		filter: brightness(1.08);
	}

	:global(.driver-popover.prmsh-tour :focus-visible) {
		outline: var(--focus);
		outline-offset: 3px;
	}

	/* Arrow: only the visible side of the border triangle takes the fill. */
	:global(.driver-popover.prmsh-tour .driver-popover-arrow-side-top) {
		border-top-color: var(--c-border-strong);
	}
	:global(.driver-popover.prmsh-tour .driver-popover-arrow-side-bottom) {
		border-bottom-color: var(--c-border-strong);
	}
	:global(.driver-popover.prmsh-tour .driver-popover-arrow-side-left) {
		border-left-color: var(--c-border-strong);
	}
	:global(.driver-popover.prmsh-tour .driver-popover-arrow-side-right) {
		border-right-color: var(--c-border-strong);
	}
</style>
