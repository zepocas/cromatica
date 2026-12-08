<script lang="ts">
  import { untrack, type Snippet } from 'svelte';
  import type { Design } from '../design/design';
  import type { PreviewHandle } from '../preview/preview';
  import { createAutoPreview } from '../preview/preview-worker';
  import { isTypingTarget } from './state/keys';
  import { glowKey } from './controls/glow';
  import { currentScale } from './state/ui-scale';
  import type { CanvasView } from './state/view.svelte';

  interface Props {
    design: Design;
    aspect: number;
    /** Show the frame at this shape, stretching the picture to it (the monitors' stretch fit); null = as drawn. */
    stretchTo?: number | null;
    paused?: boolean;
    /** Rendered over the canvas, in a box that matches its displayed rect exactly. */
    overlay?: Snippet;
    docked?: boolean;
    barred?: boolean;
    /** Pinch/zoom and pan of the frame. Screen only: never reaches the design or the export. */
    view: CanvasView;
    /** False while something else (the "more like this" grid) covers the frame; it shows fitted. */
    zoomable?: boolean;
    /** Alone on the screen: the × shows on pointer movement and calls onexitfullscreen. */
    fullscreen?: boolean;
    onexitfullscreen?: () => void;
    /** Alt-scroll zooms the image about the pointer: a factor, and the pointer in composition units (frame height = 1, +y up). */
    onimagezoom?: (factor: number, x: number, y: number) => void;
    /** Alt-drag moves the image on the frame: called with the step in composition units (frame height = 1, +y up). */
    onimagepan?: (dx: number, dy: number) => void;
  }

  let {
    design,
    aspect,
    stretchTo = null,
    paused = false,
    overlay,
    docked = false,
    barred = false,
    view,
    zoomable = true,
    fullscreen = false,
    onexitfullscreen,
    onimagepan,
    onimagezoom,
  }: Props = $props();

  /** Wheel pixels per e-fold of zoom; a trackpad pinch arrives as ctrl + wheel. */
  const PINCH_SENSITIVITY = 100;
  /** A mouse notch reports about 100 px at once, a pinch a few; capping keeps a notch to a fine step, as a trackpad feels. */
  const MAX_WHEEL_DELTA = 20;

  let container: HTMLDivElement;
  let frame: HTMLDivElement;
  let canvas: HTMLCanvasElement;
  let controller: PreviewHandle | null = null;
  let error = $state('');

  $effect(() => {
    try {
      controller = createAutoPreview(
        canvas,
        untrack(() => design),
        {
          container,
          aspect: untrack(() => aspect),
          onError: (message) => (error = message),
        },
      );
    } catch (err) {
      error = err instanceof Error ? err.message : String(err);
    }
    return () => {
      controller?.dispose();
      controller = null;
    };
  });

  $effect(() => controller?.setDesign(design));
  $effect(() => controller?.setAspect(aspect));
  $effect(() => controller?.setDisplayAspect(stretchTo));
  $effect(() => controller?.setPaused(paused));

  // A new shape is a new composition: start fitted.
  $effect(() => {
    void aspect; // read only so the effect re-runs when the shape changes
    view.reset();
  });

  export function zoomBy(factor: number) {
    view.zoomAt(factor, 0, 0, frame.offsetWidth, frame.offsetHeight);
  }

  /** A pointer position from the frame's centre, which is the viewport's centre. */
  function fromCentre(e: { clientX: number; clientY: number }): [number, number] {
    const r = container.getBoundingClientRect();
    const k = currentScale();
    return [(e.clientX - (r.left + r.width / 2)) / k, (e.clientY - (r.top + r.height / 2)) / k];
  }

  // Safari sends a pinch as gesture events, not ctrl + wheel.
  interface GestureLike extends Event {
    scale: number;
    clientX: number;
    clientY: number;
  }

  $effect(() => {
    let startZoom = 1;
    const onWheel = (e: WheelEvent) => {
      if (!zoomable) return;
      // Also keeps the browser from zooming the whole page.
      e.preventDefault();
      if (e.altKey && onimagezoom) {
        const [x, y] = fromCentre(e);
        const unit = frame.offsetHeight * view.zoom;
        // The frame's centre sits at the view's offset, so measure the pointer from there, in frame heights.
        const delta = Math.max(-MAX_WHEEL_DELTA, Math.min(MAX_WHEEL_DELTA, e.deltaY || e.deltaX));
        onimagezoom(Math.exp(-delta / PINCH_SENSITIVITY), (x - view.x) / unit, -(y - view.y) / unit);
      } else if (e.ctrlKey) {
        const [cx, cy] = fromCentre(e);
        const delta = Math.max(-MAX_WHEEL_DELTA, Math.min(MAX_WHEEL_DELTA, e.deltaY));
        view.zoomAt(Math.exp(-delta / PINCH_SENSITIVITY), cx, cy, frame.offsetWidth, frame.offsetHeight);
      } else {
        const k = currentScale();
        view.panBy(-e.deltaX / k, -e.deltaY / k, frame.offsetWidth, frame.offsetHeight);
      }
    };
    const onGestureStart = (e: Event) => {
      e.preventDefault();
      startZoom = view.zoom;
    };
    const onGestureChange = (e: Event) => {
      e.preventDefault();
      if (!zoomable) return;
      const g = e as GestureLike;
      const [cx, cy] = fromCentre(g);
      view.zoomAt((startZoom * g.scale) / view.zoom, cx, cy, frame.offsetWidth, frame.offsetHeight);
    };
    container.addEventListener('wheel', onWheel, { passive: false });
    container.addEventListener('gesturestart', onGestureStart);
    container.addEventListener('gesturechange', onGestureChange);
    return () => {
      container.removeEventListener('wheel', onWheel);
      container.removeEventListener('gesturestart', onGestureStart);
      container.removeEventListener('gesturechange', onGestureChange);
    };
  });

  let pan: { pointerId: number; x: number; y: number; image: boolean } | null = null;
  let panning = $state(false);

  /** Alt takes the drag before any handle does: the image moves, whatever is under the pointer. */
  function onPointerDownCapture(e: PointerEvent) {
    if (!e.altKey || !onimagepan || !zoomable || e.button !== 0) return;
    e.preventDefault();
    e.stopPropagation();
    pan = { pointerId: e.pointerId, x: e.clientX, y: e.clientY, image: true };
    panning = true;
    container.setPointerCapture(e.pointerId);
  }

  function onPointerDown(e: PointerEvent) {
    if (!zoomable || !view.zoomed || e.button !== 0) return;
    if ((e.target as HTMLElement).closest('[data-point], [data-node], button')) return;
    pan = { pointerId: e.pointerId, x: e.clientX, y: e.clientY, image: false };
    panning = true;
    container.setPointerCapture(e.pointerId);
  }

  function onPointerMove(e: PointerEvent) {
    if (!pan || e.pointerId !== pan.pointerId) return;
    const k = currentScale();
    const dx = (e.clientX - pan.x) / k;
    const dy = (e.clientY - pan.y) / k;
    if (pan.image) {
      // The frame is one unit tall on screen at the view's zoom.
      const unit = frame.offsetHeight * view.zoom;
      onimagepan?.(dx / unit, -dy / unit);
    } else view.panBy(dx, dy, frame.offsetWidth, frame.offsetHeight);
    pan.x = e.clientX;
    pan.y = e.clientY;
  }

  function endPan(e: PointerEvent) {
    if (!pan || e.pointerId !== pan.pointerId) return;
    pan = null;
    panning = false;
    if (container.hasPointerCapture(e.pointerId)) container.releasePointerCapture(e.pointerId);
  }

  /** Alt held over the preview: the cursor says a drag now moves the image. */
  let alt = $state(false);

  function onKeyDown(e: KeyboardEvent) {
    alt = e.altKey;
    if (e.key !== '0' || e.metaKey || e.ctrlKey || e.altKey || isTypingTarget(e.target)) return;
    view.reset();
    glowKey('fit');
  }

  /** The × fades out after the pointer rests, so it never sits on the wallpaper. */
  const EXIT_IDLE_MS = 2000;
  let exitVisible = $state(false);
  let exitTimer: ReturnType<typeof setTimeout> | undefined;

  function wakeExit() {
    if (!fullscreen) return;
    exitVisible = true;
    clearTimeout(exitTimer);
    exitTimer = setTimeout(() => (exitVisible = false), EXIT_IDLE_MS);
  }

  $effect(() => {
    if (fullscreen) wakeExit();
    else {
      clearTimeout(exitTimer);
      exitVisible = false;
    }
    return () => clearTimeout(exitTimer);
  });

  const shown = $derived(zoomable && view.zoomed);
</script>

<svelte:window onkeydown={onKeyDown} onkeyup={(e) => (alt = e.altKey)} onblur={() => (alt = false)} />

<div
  class="viewport"
  class:docked
  class:barred
  class:zoomed={shown}
  class:panning
  class:alt={alt && !!onimagepan && zoomable}
  bind:this={container}
  role="presentation"
  onpointerdowncapture={onPointerDownCapture}
  onpointerdown={onPointerDown}
  onpointermove={(e) => {
    onPointerMove(e);
    wakeExit();
  }}
  onpointerup={endPan}
  onpointercancel={endPan}
>
  <!-- The frame hugs the letterboxed canvas, so the overlay shares its rect. -->
  <div
    class="frame"
    bind:this={frame}
    style:--zoom={shown ? view.zoom : 1}
    style:transform={shown ? `translate(${view.x}px, ${view.y}px) scale(${view.zoom})` : undefined}
  >
    <canvas bind:this={canvas} data-testid="preview-canvas"></canvas>
    {@render overlay?.()}
  </div>
  {#if fullscreen}
    <button
      class="exit"
      class:visible={exitVisible}
      aria-label="Exit full screen"
      title="Exit full screen (Esc)"
      onclick={onexitfullscreen}
    >
      ×
    </button>
  {/if}
  {#if error}
    <p class="error">Preview unavailable: {error}</p>
  {/if}
</div>

<style>
  .viewport {
    position: fixed;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
  }
  .viewport.docked {
    inset: var(--gap-page) var(--gap-page) var(--gap-page) calc(var(--sidebar) + var(--gap-page));
  }
  .viewport.barred {
    bottom: var(--statusbar);
  }
  .viewport.barred.docked {
    bottom: calc(var(--gap-page) + var(--statusbar));
  }
  .viewport.zoomed {
    cursor: grab;
    touch-action: none;
  }
  /* Over the handles too: Alt takes their drag. */
  .viewport.alt,
  .viewport.alt :global(*) {
    cursor: grab;
  }
  .viewport.panning,
  .viewport.panning :global(*) {
    cursor: grabbing;
  }
  .viewport.panning {
    cursor: grabbing;
  }
  .exit {
    position: absolute;
    top: 12px;
    right: 12px;
    width: 28px;
    height: 28px;
    padding: 0;
    font-size: 18px;
    line-height: 1;
    color: #dcd9d2;
    background: rgba(21, 21, 20, 0.88);
    border: 0;
    cursor: pointer;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s;
  }
  .exit.visible {
    opacity: 1;
    pointer-events: auto;
  }
  .viewport:has(.exit) {
    cursor: none;
  }
  .viewport:has(.exit.visible) {
    cursor: default;
  }
  .frame {
    position: relative;
    flex: none;
    /* Keeps the radius ring of a big point inside the frame. */
    overflow: hidden;
  }
  canvas {
    display: block;
  }
  .error {
    position: absolute;
    color: #f88;
  }
</style>
