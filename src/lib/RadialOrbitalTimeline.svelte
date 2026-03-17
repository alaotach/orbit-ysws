<script>
  import { onMount } from 'svelte';
  import PixelCanvas from './PixelCanvas.svelte';

  export let timelineData = [];

  let selectedId = null;
  let previewId = null;
  let rotationAngle = -90;
  let autoRotate = true;
  let orbitRadius = 205;
  let hoveredPanel = false;

  const statusLabel = {
    completed: 'COMPLETE',
    'in-progress': 'IN PROGRESS',
    pending: 'PENDING'
  };

  const getStatusClass = (status) => {
    if (status === 'completed') return 'status-completed';
    if (status === 'in-progress') return 'status-progress';
    return 'status-pending';
  };

  const getIconPath = (icon) => {
    if (icon === 'star') {
      return 'M12 3.75 14.78 9.38 21 10.28l-4.5 4.38 1.06 6.17L12 17.9l-5.56 2.93 1.06-6.17L3 10.28l6.22-.9L12 3.75Z';
    }

    if (icon === 'wrench') {
      return 'm14.7 6.3 3 3-8.8 8.8a2.12 2.12 0 1 1-3-3l8.8-8.8ZM16 3l5 5';
    }

    if (icon === 'rocket') {
      return 'M4.5 19.5c2-1 3.5-2.5 4.5-4.5m4-8c2.9-1 5.7-.3 7.5 1.5-1.8 1.8-2.5 4.6-1.5 7.5-2.1.8-4.4.8-6.5 0L7 21l.5-5.5c-.8-2.1-.8-4.4 0-6.5C10.4 7.3 13.2 6.6 16 7Zm-1 4h.01';
    }

    if (icon === 'clock') {
      return 'M12 6.75V12l3.75 2.25M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z';
    }

    if (icon === 'bolt') {
      return 'M13 2 5.5 13H11L9.5 22 18.5 10.5H13L13 2Z';
    }

    if (icon === 'gift') {
      return 'M20.25 12v6a1.5 1.5 0 0 1-1.5 1.5H5.25A1.5 1.5 0 0 1 3.75 18v-6m16.5 0H3.75m0 0V7.5A1.5 1.5 0 0 1 5.25 6h13.5a1.5 1.5 0 0 1 1.5 1.5V12M12 6v13.5M9.75 6a2.25 2.25 0 1 1 0-4.5c1.83 0 2.25 2.25 2.25 2.25S11.58 6 9.75 6Zm4.5 0A2.25 2.25 0 1 0 14.25 1.5C12.42 1.5 12 3.75 12 3.75S12.42 6 14.25 6Z';
    }

    return 'M3.75 10.5 12 6l8.25 4.5v7.5L12 22.5 3.75 18v-7.5Zm8.25 0v12';
  };

  const selectItem = (id) => {
    selectedId = id;
  };

  const previewItem = (id) => {
    previewId = id;
  };

  const clearPreview = () => {
    previewId = null;
  };

  const calculateNodePosition = (index, total) => {
    const angle = ((index / total) * 360 + rotationAngle) % 360;
    const radian = (angle * Math.PI) / 180;
    const x = orbitRadius * Math.cos(radian);
    const y = orbitRadius * Math.sin(radian);
    const depth = (Math.sin(radian) + 1) / 2;
    const scale = 0.82 + depth * 0.32;
    const opacity = 0.48 + depth * 0.52;
    const zIndex = Math.round(20 + depth * 80);

    return { x, y, scale, opacity, zIndex };
  };

  const updateRadius = () => {
    if (window.innerWidth <= 480) {
      orbitRadius = 138;
      return;
    }

    if (window.innerWidth <= 760) {
      orbitRadius = 158;
      return;
    }

    if (window.innerWidth <= 1080) {
      orbitRadius = 178;
      return;
    }

    orbitRadius = 205;
  };

  $: if (!selectedId && timelineData.length > 0) {
    selectedId = timelineData[0].id;
  }

  $: activeId = previewId ?? selectedId;
  $: selectedItem = timelineData.find((item) => item.id === activeId) || timelineData[0];
  $: relatedItems = selectedItem
    ? timelineData.filter((item) => selectedItem.relatedIds?.includes(item.id))
    : [];

  onMount(() => {
    updateRadius();
    window.addEventListener('resize', updateRadius);

    const timer = setInterval(() => {
      if (!autoRotate) return;
      rotationAngle = Number(((rotationAngle + 0.18) % 360).toFixed(3));
    }, 50);

    return () => {
      clearInterval(timer);
      window.removeEventListener('resize', updateRadius);
    };
  });
</script>

<section class="timeline-shell">
  <div class="timeline-frame">
    <article
      class="timeline-panel"
      on:mouseenter={() => (hoveredPanel = true)}
      on:mouseleave={() => (hoveredPanel = false)}
    >
      <PixelCanvas
        active={hoveredPanel}
        gap={10}
        speed={24}
        colors={['#dbeafe', '#93c5fd', '#60a5fa']}
        variant="default"
      />

      <div class="timeline-panel-top">
        <div>
          <p class="timeline-kicker">Active Flight Plan</p>
          <h3>{selectedItem?.title}</h3>
        </div>
      </div>

      <div class="timeline-meta">
        <span class={`node-status ${getStatusClass(selectedItem?.status)}`}>{statusLabel[selectedItem?.status]}</span>
        <span class="node-date">{selectedItem?.date}</span>
        <span class="timeline-energy">{selectedItem?.energy}% charged</span>
      </div>

      <p class="timeline-summary">{selectedItem?.content}</p>

      {#if selectedItem?.detail && selectedItem.detail.length > 0}
        <ul class="node-detail">
          {#each selectedItem.detail as bullet}
            <li>{bullet}</li>
          {/each}
        </ul>
      {/if}

      <div class="energy-block">
        <div class="energy-head">
          <span>Orbit Energy</span>
          <span>{selectedItem?.energy}%</span>
        </div>
        <div class="energy-track">
          <div class="energy-fill" style={`width:${selectedItem?.energy || 0}%`}></div>
        </div>
      </div>

      {#if selectedItem?.link}
        <a class="node-link" href={selectedItem.link.href} target="_blank" rel="noreferrer">
          {selectedItem.link.text}
        </a>
      {/if}

      {#if relatedItems.length > 0}
        <div class="timeline-related">
          <p>Connected checkpoints</p>
          <div class="links-row">
            {#each relatedItems as item}
              <button type="button" on:click={() => selectItem(item.id)}>{item.title}</button>
            {/each}
          </div>
        </div>
      {/if}
    </article>

    <div class="timeline-visual">
      <div class="timeline-visual-head">
        <p>Mission Flight Path</p>
        <span>{timelineData.length} checkpoints</span>
      </div>

      <div class="orbit-stage">
        <div class="orbit-ring orbit-ring-outer"></div>
        <div class="orbit-ring orbit-ring-mid"></div>
        <div class="orbit-ring orbit-ring-inner"></div>

        <div class="orbit-core">
          <div class="core-dot"></div>
          <p>ORBIT CORE</p>
        </div>

        {#each timelineData as item, index}
          {@const position = calculateNodePosition(index, timelineData.length)}
          {@const isActive = selectedItem?.id === item.id}
          {@const isConnected = selectedItem?.relatedIds?.includes(item.id)}

          <button
            type="button"
            class={`orbit-node ${isActive ? 'active' : ''} ${isConnected ? 'connected' : ''}`}
            style={`left: calc(50% + ${position.x}px); top: calc(50% + ${position.y}px); --scale:${position.scale}; z-index:${isActive ? 150 : position.zIndex}; opacity:${isActive ? 1 : position.opacity};`}
            on:click={() => selectItem(item.id)}
            on:mouseenter={() => previewItem(item.id)}
            on:mouseleave={clearPreview}
            aria-label={`Select ${item.title}`}
          >
            <span class="orbit-node-dot">
              <span class="orbit-node-index">{String(index + 1).padStart(2, '0')}</span>
              <svg viewBox="0 0 24 24" aria-hidden="true" class="orbit-node-icon">
                <path d={getIconPath(item.icon)}></path>
              </svg>
            </span>
            <span class="orbit-node-title">{item.title}</span>
          </button>
        {/each}
      </div>

      <div class="timeline-chip-row">
        {#each timelineData as item}
          <button
            type="button"
            class={`timeline-chip ${selectedItem?.id === item.id ? 'active' : ''}`}
            on:click={() => selectItem(item.id)}
            on:mouseenter={() => previewItem(item.id)}
            on:mouseleave={clearPreview}
          >
            {item.title}
          </button>
        {/each}
      </div>
    </div>
  </div>
</section>
