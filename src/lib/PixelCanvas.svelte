<script>
  import { onDestroy, onMount } from 'svelte';

  class Pixel {
    constructor(context, x, y, color, speed, delay, width, height) {
      this.ctx = context;
      this.x = x;
      this.y = y;
      this.color = color;
      this.width = width;
      this.height = height;
      this.speed = this.random(0.1, 0.9) * speed;
      this.size = 0;
      this.sizeStep = Math.random() * 0.4;
      this.minSize = 0.5;
      this.maxSizeInteger = 2;
      this.maxSize = this.random(this.minSize, this.maxSizeInteger);
      this.delay = delay;
      this.counter = 0;
      this.counterStep = Math.random() * 4 + (this.width + this.height) * 0.01;
      this.isIdle = false;
      this.isReverse = false;
      this.isShimmer = false;
    }

    random(min, max) {
      return Math.random() * (max - min) + min;
    }

    draw() {
      const centerOffset = this.maxSizeInteger * 0.5 - this.size * 0.5;
      this.ctx.fillStyle = this.color;
      this.ctx.fillRect(this.x + centerOffset, this.y + centerOffset, this.size, this.size);
    }

    appear() {
      this.isIdle = false;

      if (this.counter <= this.delay) {
        this.counter += this.counterStep;
        return;
      }

      if (this.size >= this.maxSize) {
        this.isShimmer = true;
      }

      if (this.isShimmer) {
        this.shimmer();
      } else {
        this.size += this.sizeStep;
      }

      this.draw();
    }

    disappear() {
      this.isShimmer = false;
      this.counter = 0;

      if (this.size <= 0) {
        this.isIdle = true;
        return;
      }

      this.size -= 0.1;
      this.draw();
    }

    shimmer() {
      if (this.size >= this.maxSize) {
        this.isReverse = true;
      } else if (this.size <= this.minSize) {
        this.isReverse = false;
      }

      if (this.isReverse) {
        this.size -= this.speed;
      } else {
        this.size += this.speed;
      }
    }
  }

  export let gap = 8;
  export let speed = 26;
  export let colors = ['#e0f2fe', '#7dd3fc', '#0ea5e9'];
  export let variant = 'default';
  export let active = false;

  let canvasEl;
  let context;
  let pixels = [];
  let animation = null;
  let resizeObserver = null;
  let reducedMotion = false;
  let cssWidth = 0;
  let cssHeight = 0;

  const timeInterval = 1000 / 60;
  let timePrevious = performance.now();

  const clampGap = () => Math.max(4, Math.min(50, Number(gap) || 5));
  const effectiveSpeed = () => {
    const value = Math.max(0, Math.min(100, Number(speed) || 35)) * 0.001;
    return reducedMotion ? 0 : value;
  };

  const distanceToCenter = (x, y) => {
    const dx = x - cssWidth / 2;
    const dy = y - cssHeight / 2;
    return Math.sqrt(dx * dx + dy * dy);
  };

  const distanceToBottomLeft = (x, y) => {
    const dx = x;
    const dy = cssHeight - y;
    return Math.sqrt(dx * dx + dy * dy);
  };

  const createPixels = () => {
    if (!context || cssWidth === 0 || cssHeight === 0) return;

    pixels = [];
    const pxGap = clampGap();

    for (let x = 0; x < cssWidth; x += pxGap) {
      for (let y = 0; y < cssHeight; y += pxGap) {
        const color = colors[Math.floor(Math.random() * colors.length)] || '#e0f2fe';
        const delay = reducedMotion
          ? 0
          : variant === 'icon'
            ? distanceToCenter(x, y)
            : distanceToBottomLeft(x, y);

        pixels.push(new Pixel(context, x, y, color, effectiveSpeed(), delay, cssWidth, cssHeight));
      }
    }
  };

  const handleResize = () => {
    if (!canvasEl || !context) return;

    const rect = canvasEl.getBoundingClientRect();
    if (rect.width === 0 || rect.height === 0) return;

    cssWidth = Math.floor(rect.width);
    cssHeight = Math.floor(rect.height);

    const dpr = window.devicePixelRatio || 1;
    canvasEl.width = Math.floor(cssWidth * dpr);
    canvasEl.height = Math.floor(cssHeight * dpr);
    canvasEl.style.width = `${cssWidth}px`;
    canvasEl.style.height = `${cssHeight}px`;

    context.setTransform(1, 0, 0, 1, 0, 0);
    context.scale(dpr, dpr);

    createPixels();
  };

  const startAnimation = (mode) => {
    if (!context) return;

    if (animation) {
      cancelAnimationFrame(animation);
      animation = null;
    }

    const animate = () => {
      animation = requestAnimationFrame(animate);

      const timeNow = performance.now();
      const timePassed = timeNow - timePrevious;
      if (timePassed < timeInterval) return;
      timePrevious = timeNow - (timePassed % timeInterval);

      context.clearRect(0, 0, cssWidth, cssHeight);

      let allIdle = true;
      for (const pixel of pixels) {
        pixel[mode]();
        if (!pixel.isIdle) {
          allIdle = false;
        }
      }

      if (allIdle) {
        cancelAnimationFrame(animation);
        animation = null;
      }
    };

    animate();
  };

  $: if (context && pixels.length) {
    startAnimation(active ? 'appear' : 'disappear');
  }

  onMount(() => {
    reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    context = canvasEl.getContext('2d');
    handleResize();

    resizeObserver = new ResizeObserver(() => {
      requestAnimationFrame(() => {
        handleResize();
        startAnimation(active ? 'appear' : 'disappear');
      });
    });

    resizeObserver.observe(canvasEl);
  });

  onDestroy(() => {
    if (animation) {
      cancelAnimationFrame(animation);
      animation = null;
    }

    resizeObserver?.disconnect();
    resizeObserver = null;
  });
</script>

<div class="pixel-canvas-wrap" aria-hidden="true">
  <canvas bind:this={canvasEl}></canvas>
</div>

<style>
  .pixel-canvas-wrap {
    position: absolute;
    inset: 0;
    pointer-events: none;
    z-index: 0;
  }

  canvas {
    width: 100%;
    height: 100%;
    display: block;
  }
</style>
