<script>
  import { onMount } from 'svelte';
  import SpaceBackground from './lib/SpaceBackground.svelte';
  import RadialOrbitalTimeline from './lib/RadialOrbitalTimeline.svelte';
  import PixelCanvas from './lib/PixelCanvas.svelte';

  const launchDeadline = new Date('2026-08-31T23:59:59Z').getTime();

  let now = Date.now();
  let searchQuery = '';
  let activeStatus = 'all';
  let theme = 'dark';
  let hoveredMission = '';
  let hoveredReward = '';
  let hoveredLeader = '';

  const nodes = [
    {
      id: 1,
      icon: 'star',
      title: 'What is Orbit?',
      date: 'Overview',
      content: 'Orbit is a YSWS where your project is a mission, your submission is a launch, and your hours become Orbits.',
      detail: [
        'Build space, astronomy, or exploration projects',
        'Earn rewards by putting your project into orbit',
        'Open to all Hack Club members',
        'Projects = Missions · Submissions = Launches · Points = Orbits'
      ],
      relatedIds: [2, 7],
      status: 'completed',
      energy: 100
    },
    {
      id: 2,
      icon: 'wrench',
      title: 'Build Mission',
      date: 'Phase 1',
      content: 'Make a space-related project. It must be original, built by you, and proof must be submitted.',
      detail: [
        'Must be space, astronomy, or exploration themed',
        'Must be built entirely by yourself - no AI writing your code',
        'Must include a public repo or live demo',
        'Track your hours honestly - this is your Orbit count'
      ],
      relatedIds: [1, 3],
      status: 'completed',
      energy: 88
    },
    {
      id: 3,
      icon: 'rocket',
      title: 'Launch Mission',
      date: 'Phase 2',
      content: 'Submit your mission with proof of work. Fill in the launch form to enter orbit.',
      detail: [
        'Name - your hacker callsign',
        'Project title - your mission name',
        'GitHub / Demo link - proof of launch',
        'Hours worked - counts as your Orbits',
        'Optional screenshot - for the archive'
      ],
      link: { text: 'Open Launch Form ->', href: 'https://forms.hackclub.com' },
      relatedIds: [2, 4],
      status: 'in-progress',
      energy: 72
    },
    {
      id: 4,
      icon: 'clock',
      title: 'Mission Window',
      date: 'Deadline',
      content: 'The mission window closes August 31, 2026. Launches must be submitted before then.',
      detail: [
        'Deadline: August 31, 2026 - 23:59 UTC',
        'No extensions after close',
        'Submit early to leave time for revisions',
        'YSWS without urgency = low participation'
      ],
      relatedIds: [3, 5],
      status: 'in-progress',
      energy: 60
    },
    {
      id: 5,
      icon: 'bolt',
      title: 'Earn Orbits',
      date: 'Economy',
      content: '1 Orbit = 1 hour of honest work. Orbits build up as you ship.',
      detail: [
        '5 Orbits  ->  Starter payload zone',
        '10 Orbits ->  Level-up reward zone',
        '20+ Orbits -> High-value payloads',
        'More hours = more Orbits = better rewards'
      ],
      relatedIds: [4, 6],
      status: 'pending',
      energy: 45
    },
    {
      id: 6,
      icon: 'gift',
      title: 'Payload Rewards',
      date: 'Rewards',
      content: 'Redeem your Orbits for real cosmic payload rewards shipped to you.',
      detail: [
        'Orbit Poster Pack - 5 to 10 Orbits',
        'Space Plush - 15 to 20 Orbits',
        'Mini Telescope - 25 to 30 Orbits',
        'Mystery Mission Box - Variable'
      ],
      relatedIds: [5, 7],
      status: 'pending',
      energy: 30
    },
    {
      id: 7,
      icon: 'satellite',
      title: 'Mission Archive',
      date: 'Gallery',
      content: 'See what other cadets have launched. Get inspired. Then ship yours.',
      detail: [
        'ISS Tracker Dashboard - 11 Orbits (@nova-coder)',
        'Planet Generator - 17 Orbits (@stellarfox)',
        'Lunar Rover Sim - 24 Orbits (@cosmosbyte)',
        'Constellation Book - 8 Orbits (@orbitalmint)'
      ],
      link: { text: 'Join Mission Control ->', href: 'https://hackclub.com/slack' },
      relatedIds: [6, 1],
      status: 'pending',
      energy: 18
    }
  ];

  const missionStatuses = ['all', 'submitted', 'pending', 'approved', 'featured'];

  const missionFeed = [
    {
      title: 'ISS Tracker Dashboard',
      builder: '@nova-coder',
      status: 'approved',
      orbits: 11,
      tags: ['data-viz', 'api'],
      link: 'https://github.com/hackclub',
      submittedAt: '2026-03-01'
    },
    {
      title: 'Planet Generator',
      builder: '@stellarfox',
      status: 'featured',
      orbits: 17,
      tags: ['graphics', 'three.js'],
      link: 'https://github.com/hackclub',
      submittedAt: '2026-02-26'
    },
    {
      title: 'Lunar Rover Simulator',
      builder: '@cosmosbyte',
      status: 'approved',
      orbits: 24,
      tags: ['game', 'physics'],
      link: 'https://github.com/hackclub',
      submittedAt: '2026-03-04'
    },
    {
      title: 'Meteor Classifier',
      builder: '@keplerkid',
      status: 'pending',
      orbits: 13,
      tags: ['ml', 'python'],
      link: 'https://github.com/hackclub',
      submittedAt: '2026-03-11'
    },
    {
      title: 'Constellation Storybook',
      builder: '@orbitalmint',
      status: 'submitted',
      orbits: 8,
      tags: ['web', 'education'],
      link: 'https://github.com/hackclub',
      submittedAt: '2026-03-14'
    },
    {
      title: 'Space Debris Radar',
      builder: '@radarsage',
      status: 'pending',
      orbits: 19,
      tags: ['hardware', 'iot'],
      link: 'https://github.com/hackclub',
      submittedAt: '2026-03-10'
    }
  ];

  const rewardTiers = [
    { name: 'Starter Payload', unlockAt: 5, items: ['Orbit Sticker Pack', 'Mission Patch'] },
    { name: 'Builder Payload', unlockAt: 10, items: ['Poster Pack', 'Space Plush'] },
    { name: 'Navigator Payload', unlockAt: 20, items: ['Mini Telescope', 'Mystery Box'] },
    { name: 'Commander Payload', unlockAt: 30, items: ['Orbit Hoodie', 'Limited Crew Kit'] }
  ];

  const leaderboard = [
    { name: '@cosmosbyte', projects: 2, orbits: 29 },
    { name: '@stellarfox', projects: 1, orbits: 17 },
    { name: '@radarsage', projects: 1, orbits: 19 },
    { name: '@nova-coder', projects: 1, orbits: 11 },
    { name: '@orbitalmint', projects: 1, orbits: 8 }
  ].sort((a, b) => b.orbits - a.orbits);

  const faqs = [
    {
      q: 'Can I submit an unfinished project?',
      a: 'Yes. As long as your core mission objective works and your repo has clear progress, launch it before the deadline.'
    },
    {
      q: 'How are Orbits verified?',
      a: 'Reviewers check your commit history, demo quality, and documentation to confirm your reported hours.'
    },
    {
      q: 'Can I submit more than one mission?',
      a: 'Absolutely. Multiple launches are allowed. Your Orbit total combines all approved mission hours.'
    },
    {
      q: 'What type of projects are strongest?',
      a: 'Projects with clear purpose, polished UX, and public demos. Bonus if your work helps others learn about space.'
    }
  ];

  const getCountdown = (timeLeftMs) => {
    const totalSeconds = Math.floor(Math.max(0, timeLeftMs) / 1000);
    const days = Math.floor(totalSeconds / 86400);
    const hours = Math.floor((totalSeconds % 86400) / 3600);
    const minutes = Math.floor((totalSeconds % 3600) / 60);
    const seconds = totalSeconds % 60;
    return {
      days: String(days).padStart(2, '0'),
      hours: String(hours).padStart(2, '0'),
      minutes: String(minutes).padStart(2, '0'),
      seconds: String(seconds).padStart(2, '0')
    };
  };

  const getStatusClass = (status) => {
    if (status === 'approved') return 'status-approved';
    if (status === 'featured') return 'status-featured';
    if (status === 'pending') return 'status-pending';
    return 'status-submitted';
  };

  const toggleTheme = () => {
    theme = theme === 'dark' ? 'light' : 'dark';
    localStorage.setItem('orbit-theme', theme);
  };

  $: timeLeft = launchDeadline - now;
  $: countdown = getCountdown(timeLeft);
  $: filteredMissions = missionFeed.filter((mission) => {
    const matchesStatus = activeStatus === 'all' || mission.status === activeStatus;
    const search = searchQuery.trim().toLowerCase();
    const matchesSearch =
      !search ||
      mission.title.toLowerCase().includes(search) ||
      mission.builder.toLowerCase().includes(search) ||
      mission.tags.join(' ').toLowerCase().includes(search);

    return matchesStatus && matchesSearch;
  });

  onMount(() => {
    theme = localStorage.getItem('orbit-theme') || 'dark';

    const timer = setInterval(() => {
      now = Date.now();
    }, 1000);

    return () => clearInterval(timer);
  });
</script>

<SpaceBackground />

<div class={`page-shell ${theme === 'light' ? 'theme-light' : ''}`}>
  <header class="topbar">
    <a class="hackclub-flag" href="https://hackclub.com" target="_blank" rel="noreferrer">
      <img src="https://assets.hackclub.com/flag-orpheus-top.svg" alt="Hack Club" />
    </a>

    <nav class="main-nav">
      <a href="#timeline">Timeline</a>
      <a href="#missions">Missions</a>
      <a href="#rewards">Rewards</a>
      <a href="#faq">FAQ</a>
    </nav>

    <div class="topbar-actions">
      <button type="button" class="theme-toggle" on:click={toggleTheme}>
        {theme === 'dark' ? 'Light Mode' : 'Dark Mode'}
      </button>
      <a class="community-link" href="https://hackclub.com/slack" target="_blank" rel="noreferrer">Mission Control</a>
    </div>
  </header>

  <main class="content">
    <section class="hero" id="top">
      <p class="eyebrow">A Hack Club YSWS</p>
      <h1>Orbit</h1>
      <p class="hero-copy">
        Build something space-themed, ship it, and convert your hours into Orbit rewards.
      </p>

      <div class="countdown-grid">
        <div><span>{countdown.days}</span><p>Days</p></div>
        <div><span>{countdown.hours}</span><p>Hours</p></div>
        <div><span>{countdown.minutes}</span><p>Minutes</p></div>
        <div><span>{countdown.seconds}</span><p>Seconds</p></div>
      </div>

      <div class="hero-cta">
        <a class="btn btn-primary" href="https://forms.hackclub.com" target="_blank" rel="noreferrer">Launch Mission</a>
        <a class="btn btn-ghost" href="#missions">Browse Mission Archive</a>
      </div>
    </section>

    <section class="surface" id="timeline">
      <div class="section-head">
        <h2>Orbital Mission Timeline</h2>
        <p>Everything you need to know, mapped as a live orbit path.</p>
      </div>
      <RadialOrbitalTimeline timelineData={nodes} />
    </section>

    <section class="surface" id="missions">
      <div class="section-head">
        <h2>Mission Archive</h2>
        <p>Filter submissions by status and search by project, builder, or tag.</p>
      </div>

      <div class="filters-row">
        <input
          type="search"
          placeholder="Search missions, builders, tags..."
          bind:value={searchQuery}
          aria-label="Search missions"
        />
        <div class="status-tabs" role="tablist" aria-label="Mission status filters">
          {#each missionStatuses as status}
            <button
              type="button"
              class:active={activeStatus === status}
              on:click={() => (activeStatus = status)}
            >{status}</button>
          {/each}
        </div>
      </div>

      <div class="mission-grid">
        {#if filteredMissions.length === 0}
          <p class="empty-state">No missions match this filter yet. Try a different status or search term.</p>
        {:else}
          {#each filteredMissions as mission}
            <article
              class={`mission-card ${hoveredMission === mission.title ? 'active' : ''}`}
              on:mouseenter={() => (hoveredMission = mission.title)}
              on:mouseleave={() => (hoveredMission = '')}
            >
              <PixelCanvas
                active={hoveredMission === mission.title}
                gap={10}
                speed={26}
                colors={['#dbeafe', '#93c5fd', '#38bdf8']}
                variant="icon"
              />
              <header>
                <p class={`mission-status ${getStatusClass(mission.status)}`}>{mission.status}</p>
                <p class="mission-date">{mission.submittedAt}</p>
              </header>
              <h3>{mission.title}</h3>
              <p class="mission-builder">by {mission.builder}</p>
              <div class="tag-row">
                {#each mission.tags as tag}
                  <span>{tag}</span>
                {/each}
              </div>
              <footer>
                <p>{mission.orbits} Orbits</p>
                <a href={mission.link} target="_blank" rel="noreferrer">Open</a>
              </footer>
            </article>
          {/each}
        {/if}
      </div>
    </section>

    <section class="surface split" id="rewards">
      <div>
        <div class="section-head">
          <h2>Payload Rewards</h2>
          <p>Work adds Orbits. Orbits unlock tiers. Tiers unlock real-world payloads.</p>
        </div>
        <div class="reward-grid">
          {#each rewardTiers as tier}
            <article
              class={`reward-card ${hoveredReward === tier.name ? 'active' : ''}`}
              on:mouseenter={() => (hoveredReward = tier.name)}
              on:mouseleave={() => (hoveredReward = '')}
            >
              <PixelCanvas
                active={hoveredReward === tier.name}
                gap={10}
                speed={24}
                colors={['#fff7cc', '#ffd670', '#f59e0b']}
                variant="icon"
              />
              <p class="reward-tier">{tier.name}</p>
              <h3>{tier.unlockAt}+ Orbits</h3>
              <ul>
                {#each tier.items as item}
                  <li>{item}</li>
                {/each}
              </ul>
            </article>
          {/each}
        </div>
      </div>

      <div>
        <div class="section-head">
          <h2>Top Explorers</h2>
          <p>Current high-score board from recent mission reviews.</p>
        </div>
        <div class="leaderboard">
          {#each leaderboard as entry, index}
            <article
              class={`leader-row ${hoveredLeader === entry.name ? 'active' : ''}`}
              on:mouseenter={() => (hoveredLeader = entry.name)}
              on:mouseleave={() => (hoveredLeader = '')}
            >
              <PixelCanvas
                active={hoveredLeader === entry.name}
                gap={11}
                speed={23}
                colors={['#ccfbf1', '#72ffd8', '#14b8a6']}
                variant="default"
              />
              <p>#{index + 1}</p>
              <p>{entry.name}</p>
              <p>{entry.projects} missions</p>
              <p>{entry.orbits} orbits</p>
            </article>
          {/each}
        </div>
      </div>
    </section>

    <section class="surface" id="faq">
      <div class="section-head">
        <h2>Mission FAQ</h2>
        <p>Quick answers before you launch.</p>
      </div>
      <div class="faq-grid">
        {#each faqs as item}
          <details>
            <summary>{item.q}</summary>
            <p>{item.a}</p>
          </details>
        {/each}
      </div>
    </section>
  </main>

  <footer class="footer">
    <p>Orbit YSWS · Launch window closes Aug 31, 2026 · Build weird space things.</p>
    <div>
      <a href="https://hackclub.com">Hack Club</a>
      <a href="https://hackclub.com/slack">Slack</a>
      <a href="https://forms.hackclub.com">Submission Form</a>
    </div>
  </footer>
</div>
