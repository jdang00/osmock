<section class="bg-white text-slate-900">
	<div class="relative h-[260px] w-full overflow-hidden bg-slate-900 sm:h-[320px]">
		<img
			src="https://images.pexels.com/photos/6145278/pexels-photo-6145278.jpeg"
			alt="Clinical exam"
			class="h-full w-full object-cover"
			loading="lazy"
		/>
		<div class="absolute inset-0 bg-slate-950/35"></div>

		<div
			class="absolute inset-x-0 bottom-0 mx-auto flex w-full max-w-5xl px-4 pb-10 sm:px-6 lg:px-0 lg:pb-12"
		>
			<h1 class="text-4xl font-semibold tracking-tight text-white sm:text-5xl lg:text-[48px]">
				Advocacy
			</h1>
		</div>
	</div>

	<div class="mx-auto max-w-3xl bg-white px-4 py-10 sm:px-6 lg:px-0 lg:py-12">
		<nav class="mb-6 text-[13px] text-slate-500">
			<a href="/" class="hover:text-sky-600">Home</a>
			<span class="mx-1 text-slate-400">&gt;</span>
			<span class="text-slate-600">Articles</span>
			<span class="mx-1 text-slate-400">&gt;</span>
			<span class="text-slate-600">Advocacy</span>
		</nav>

		<section class="mb-12">
			<header class="mb-6">
				<h2 class="text-4xl font-semibold tracking-tight text-sky-900 sm:text-[40px]">Advocacy 101</h2>
				<p class="mt-2 max-w-2xl text-slate-600">
					Start with these core pieces to understand what advocacy is, why it matters, and how to take your first
					steps as a student.
				</p>
			</header>

			<div class="grid gap-8 md:grid-cols-3">
				{#each [
					{
						tag: 'Primer',
						title: 'Advocacy basics for optometry students',
						summary:
							'Get a plain-language overview of scope expansion, access to care, and how student voices influence legislation.'
					},
					{
						tag: 'How-to',
						title: 'Talking to legislators without freaking out',
						summary:
							'Step-by-step guidance for emailing, calling, or meeting with lawmakers about optometric issues for the first time.'
					},
					{
						tag: 'Playbook',
						title: 'Your first semester advocacy checklist',
						summary:
							'A practical checklist for joining your state association, attending events, and staying plugged into bill updates.'
					}
				] as article}
					<article class="flex flex-col justify-between rounded-md border border-slate-200 bg-slate-50 px-5 py-5">
						<div>
							<p class="mb-2 text-xs font-semibold uppercase tracking-wide text-sky-700">{article.tag}</p>
							<h3 class="mb-2 text-base font-semibold leading-snug text-sky-900">
								<span class="hover:text-sky-700">{article.title}</span>
							</h3>
							<p class="text-sm text-slate-700">{article.summary}</p>
						</div>
						<button
							type="button"
							class="mt-4 inline-flex w-max items-center text-sm font-semibold text-sky-700 hover:text-sky-800"
						>
							Read article
							<span class="ml-1">→</span>
						</button>
					</article>
				{/each}
			</div>

			<div class="mt-6 flex justify-center">
				<button
					type="button"
					class="rounded-sm border border-sky-500 px-6 py-2 text-sm font-semibold text-sky-700 hover:bg-sky-50"
				>
					View more Advocacy 101 articles
				</button>
			</div>
		</section>

		<section class="mb-12">
			<header class="mb-6 flex items-baseline justify-between gap-4">
				<div>
					<h2 class="text-2xl font-semibold tracking-tight text-sky-900 sm:text-3xl">Featured Posts</h2>
					<p class="mt-2 text-sm text-slate-600">
						Stories and deep dives on scope expansion, disease management, and student leaders in advocacy.
					</p>
				</div>
			</header>

			<div class="grid gap-8 md:grid-cols-3">
				{#each [
					{
						dateLabel: 'Sep',
						day: '7',
						year: '2022',
						title: 'High-fiving in clinic: communication and connection',
						image: 'https://images.pexels.com/photos/3846022/pexels-photo-3846022.jpeg'
					},
					{
						dateLabel: 'Sep',
						day: '6',
						year: '2018',
						title: 'Managing eyelid margin disease in everyday practice',
						image: 'https://images.pexels.com/photos/5996703/pexels-photo-5996703.jpeg'
					},
					{
						dateLabel: 'Jan',
						day: '9',
						year: '2016',
						title: 'Understanding the ocular surface: a quick refresher',
						image: 'https://images.pexels.com/photos/865711/pexels-photo-865711.jpeg'
					}
				] as post}
					<article class="flex flex-col overflow-hidden rounded-sm bg-white shadow-sm ring-1 ring-slate-200/80">
						<div class="relative h-40 overflow-hidden">
							<img src={post.image} alt={post.title} class="h-full w-full object-cover" loading="lazy" />

							<div class="absolute left-5 top-5 overflow-hidden rounded-sm bg-emerald-600 text-white">
								<div class="px-3 py-1 text-[11px] font-semibold uppercase tracking-wide">
									{post.dateLabel}
								</div>
								<div class="bg-emerald-700 px-3 pb-1 text-center text-lg font-bold leading-tight">
									{post.day}
								</div>
								<div class="bg-emerald-700 px-3 pb-1 text-[10px] uppercase tracking-wide">
									{post.year}
								</div>
							</div>
						</div>

						<div class="flex flex-1 flex-col px-5 py-4">
							<h3 class="mb-2 text-[17px] font-semibold leading-snug text-sky-900">
								<button
									type="button"
									class="text-left hover:text-sky-700"
								>
									{post.title}
								</button>
							</h3>
							<p class="mb-4 line-clamp-3 text-sm text-slate-600">
								Learn from real-world clinical scenarios and concise tips you can apply in your next patient
								encounter.
							</p>
							<div class="mt-auto text-sm font-semibold text-sky-700">Read more →</div>
						</div>
					</article>
				{/each}
			</div>
			<div class="mt-6 flex justify-center">
				<button
					type="button"
					class="rounded-sm border border-sky-500 px-6 py-2 text-sm font-semibold text-sky-700 hover:bg-sky-50"
				>
					View more advocacy stories
				</button>
			</div>
		</section>

		<section>
			<header class="mb-0 flex items-baseline justify-between gap-4">
				<div>
					<h2 class="text-2xl font-semibold tracking-tight text-sky-900 sm:text-3xl">Advocacy Calendar</h2>
					<p class="mt-2 text-sm text-slate-600">
						Upcoming events, CE, and lobby days focused on student advocacy.
					</p>
				</div>
			</header>

			<div class="mt-5 flex flex-col gap-3 border-b border-sky-800 bg-sky-900 px-4 py-3 text-sm text-white sm:flex-row sm:items-center sm:justify-between">
				<div class="flex flex-wrap items-center gap-4">
					<button
						type="button"
						class="rounded-sm border border-transparent px-3 py-1.5 font-semibold hover:border-white/40"
					>
						Filter
					</button>
					<button
						type="button"
						class="inline-flex items-center gap-1 rounded-sm border border-transparent px-3 py-1.5 font-semibold hover:border-white/40"
					>
						<span>By Date</span>
						<span class="text-xs">▾</span>
					</button>
					<button
						type="button"
						class="inline-flex items-center gap-1 rounded-sm border border-transparent px-3 py-1.5 font-semibold hover:border-white/40"
					>
						<span>By Location</span>
						<span class="text-xs">▾</span>
					</button>
				</div>

				<div class="flex w-full items-center justify-end gap-2 sm:w-auto">
					<label class="relative block w-full sm:w-64">
						<span class="sr-only">Search events</span>
						<input
							type="search"
							placeholder="Search"
							class="w-full rounded-sm border border-white/40 bg-sky-900 px-3 py-1.5 text-sm text-white placeholder:text-sky-100 focus:border-white focus:outline-none"
						/>
					</label>
				</div>
			</div>

			<div class="border-x border-b border-sky-200 bg-white">
				<div class="grid gap-px border-t border-sky-200 bg-sky-200 md:grid-cols-3">
					{#each [
						{
							month: 'January',
							date: 'Jan. 7',
							title: 'Maine Legislative Day (8am–12pm)',
							subtitle: 'Maine State Day',
							location: 'Augusta, ME',
							contact: 'info@maineoptometry.org',
							note: ''
						},
						{
							month: 'January',
							date: 'Jan. 12',
							title: 'Missouri Legislative Day',
							subtitle: '',
							location: 'Jefferson City, MO',
							contact: 'lbarrettod@sbcglobal.net',
							note: ''
						},
						{
							month: 'January',
							date: 'Jan. 20',
							title: 'Kansas Legislative Day',
							subtitle: '',
							location: 'Topeka, KS',
							contact: 'todd@kansasoptometric.org',
							note: 'Hotel rooms for students provided – contact in advance.'
						},
						{
							month: 'January',
							date: 'Jan. 27',
							title: 'Washington "Day in Olympia"',
							subtitle: '',
							location: 'Olympia, WA',
							contact: 'kboyes@eyes.org',
							note: ''
						},
						{
							month: 'January',
							date: 'Jan. 28',
							title: 'Mississippi Capitol Day',
							subtitle: '',
							location: 'Jackson, MS',
							contact: 'selink@mseyes.com',
							note: ''
						},
						{
							month: 'February',
							date: 'Feb. 2',
							title: 'New Mexico State Advocacy Day',
							subtitle: '',
							location: 'Santa Fe, NM',
							contact: 'newmexicooptometry@gmail.com • 575-751-7242',
							note: ''
						},
						{
							month: 'February',
							date: 'Feb. 3',
							title: 'South Carolina Legislative Day',
							subtitle: '',
							location: 'Columbia, SC',
							contact: 'jrivers@sceyedoctors.com',
							note: ''
						},
						{
							month: 'February',
							date: 'Feb. 19',
							title: 'Oregon Advocacy Day',
							subtitle: '',
							location: 'Salem, OR',
							contact: 'geoff@oregonoptometry.org',
							note: ''
						},
						{
							month: 'February',
							date: 'Feb. 24',
							title: 'Indiana Legislative Day',
							subtitle: '',
							location: 'Indianapolis, IN',
							contact: 'tabitha@ioa.org',
							note: ''
						},
						{
							month: 'February',
							date: 'Feb. 26',
							title: 'Nebraska Legislative Luncheon with State Senators',
							subtitle: '',
							location: 'Lincoln, NE',
							contact: 'jseelhoff@assocoffice.net',
							note: ''
						},
						{
							month: 'March',
							date: 'Mar. 3',
							title: 'California Legislative Day',
							subtitle: '',
							location: 'Sacramento, CA',
							contact: 'kshultz@coavision.org',
							note: ''
						},
						{
							month: 'March',
							date: 'Mar. 5–6',
							title: 'Colorado Legislative Days',
							subtitle: '',
							location: 'Denver, CO',
							contact: 'coa@visioncare.org',
							note: ''
						},
						{
							month: 'September',
							date: 'Sep. 21 (28 backup)',
							title: 'Tennessee Legislative Day',
							subtitle: '',
							location: 'Nashville, TN',
							contact: 'patience.long@taoponline.org',
							note: ''
						}
					] as event}
						<div class="flex min-h-[160px] flex-col justify-between bg-white px-6 py-6">
							<div>
								<p class="text-xs font-semibold uppercase tracking-wide text-slate-600">
									{event.month} • {event.date}
								</p>
								<h3 class="mt-2 text-[17px] font-semibold leading-snug text-sky-900">
									<span>{event.title}</span>
								</h3>
								{#if event.subtitle}
									<p class="mt-1 text-xs font-medium text-slate-600">{event.subtitle}</p>
								{/if}
								<p class="mt-2 text-sm text-slate-700">{event.location}</p>
								<p class="mt-1 text-sm text-sky-700">{event.contact}</p>
								{#if event.note}
									<p class="mt-1 text-xs text-slate-600">{event.note}</p>
								{/if}
							</div>
						</div>
					{/each}
				</div>

				<div class="flex justify-center border-t border-sky-200 bg-white px-6 py-4">
					<button
						type="button"
						class="rounded-sm border border-sky-500 px-6 py-2 text-sm font-semibold text-sky-700 hover:bg-sky-50"
					>
						View more events
					</button>
				</div>
			</div>
		</section>
	</div>
</section>