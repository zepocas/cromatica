<script lang="ts">
  import { fly } from 'svelte/transition';
  import Glyph from './controls/Glyph.svelte';
  import { CONTEXT_SCREENS } from '../context/screens';
  import type { ExportProgress } from '../export/types';
  import Dropdown from './controls/Dropdown.svelte';
  import { glow } from './controls/glow';
  import type { EditorState } from './state/editor.svelte';
  import type { ExportSettings } from './state/export-settings.svelte';
  import type { PanelUi } from './state/panel-ui.svelte';
  import type { CanvasView } from './state/view.svelte';
  import MonitorsPanel from './overlays/MonitorsPanel.svelte';
  import type { MonitorsState } from './state/monitors.svelte';
  import { chooseScale, UI_SCALES, type UiScaleChoice } from './state/ui-scale';

  interface Props {
    editor: EditorState;
    view: CanvasView;
    ui: PanelUi;
    /** Portrait outputs list the phone screens first. */
    portrait: boolean;
    /** Beside the docked panel; otherwise the full width. */
    docked: boolean;
    monitors: MonitorsState;
    exportSettings: ExportSettings;
    exporting: boolean;
    progress: ExportProgress | null;
    error: string;
    /** A toast above the share button that isn't an error ("link copied"); the app clears it. */
    notice: string;
    onshare: () => void;
    onexport: () => void;
    oncancel: () => void;
    onzoom: (factor: number) => void;
    /** Absent where the browser can't. */
    onfullscreen?: () => void;
  }

  let {
    editor,
    view,
    docked,
    exportSettings,
    exporting,
    progress,
    error,
    notice,
    onshare,
    onexport,
    oncancel,
    ui,
    monitors,
    portrait,
    onzoom,
    onfullscreen,
  }: Props = $props();

  const percent = $derived(progress && progress.tilesTotal > 0 ? (progress.tilesDone / progress.tilesTotal) * 100 : 0);

  const SCALE_OPTIONS = [
    { value: 'auto' },
    ...UI_SCALES.map((s) => ({ value: String(s), label: `${Math.round(s * 100)}%` })),
  ];

  function setScale(value: string) {
    const choice: UiScaleChoice = UI_SCALES.find((s) => String(s) === value) ?? null;
    ui.scale = choice;
    chooseScale(choice);
  }

  const OFF = 'off';
  const ZOOM_STEP = 1.25;
  const options = $derived.by(() => {
    const first = portrait ? 'mobile' : 'desktop';
    const screens = [...CONTEXT_SCREENS].sort((a, b) => Number(a.group !== first) - Number(b.group !== first));
    return [
      { value: OFF, label: 'off' },
      ...screens.map((s) => {
        // Phones have no second screen to lay beside: off limits while the monitors are on.
        const phone = monitors.on && s.group === 'mobile';
        return {
          value: s.id,
          label: s.label,
          group: s.group,
          title: phone ? 'Not available with monitors on' : `${s.device}, ${s.os}`,
          disabled: phone,
        };
      }),
    ];
  });

  /** A mouse wheel only turns vertically; let it scroll the groups when they overflow, from anywhere on the bar. */
  function wheelSideways(e: WheelEvent) {
    const el = (e.currentTarget as HTMLElement).querySelector('.scroll');
    if (!el || e.deltaX || el.scrollWidth <= el.clientWidth) return;
    el.scrollLeft += e.deltaY;
  }

  const handles = $derived(
    editor.kind === 'mesh'
      ? { label: 'mesh points', aria: 'Mesh points', key: 'showMeshPoints' as const }
      : editor.kind === 'grid'
        ? { label: 'grid nodes', aria: 'Grid nodes', key: 'showGridNodes' as const }
        : null,
  );
</script>

<footer class="panel statusbar" class:docked aria-label="Status bar" onwheel={wheelSideways}>
  <div class="output">
    {#if exporting}
      <progress max="100" value={percent} aria-label="Export progress"></progress>
      <button class="btn" onclick={oncancel}>cancel</button>
    {:else}
      <span class="format">
        <span class="label">format</span>
        <Dropdown
          ariaLabel="Format"
          title="File type of the download"
          value={exportSettings.format}
          options={[{ value: 'png' }, { value: 'jpeg' }]}
          onchange={(f) => (exportSettings.format = f)}
        />
        <button
          class="btn strong"
          aria-label="Download"
          title="Download (⌘S)"
          onclick={onexport}
          {@attach glow('download')}
        >
          download
        </button>
      </span>
      <span class="share">
        <button
          class="btn"
          aria-label="Copy share link"
          title="Copy a link to this design"
          onclick={onshare}
          {@attach glow('share')}
        >
          share link
        </button>
        {#if notice}
          <span class="toast panel" role="status" transition:fly={{ y: 4, duration: 160 }}>
            <span class="tick" aria-hidden="true">✓</span>
            {notice}
          </span>
        {/if}
      </span>
    {/if}
    {#if error}
      <span class="msg error" role="alert" title={error}>{error}</span>
    {/if}
  </div>
  <div class="scroll">
    <span class="spacer"></span>
    <span class="group">
      <span>history</span>
      <button
        class="icon"
        aria-label="Previous shuffle"
        title="Previous shuffle (←)"
        disabled={!editor.reel.canBack}
        {@attach glow('reel-back')}
        onclick={() => editor.stepReel(-1)}
      >
        ←
      </button>
      <span class="count" aria-label="Shuffle {editor.reel.position + 1} of {editor.reel.length}">
        {editor.reel.length ? `${editor.reel.position + 1}/${editor.reel.length}` : '–'}
      </span>
      <button
        class="icon"
        aria-label="Next shuffle"
        title="Next shuffle (→)"
        disabled={!editor.reel.canForward}
        {@attach glow('reel-forward')}
        onclick={() => editor.stepReel(1)}
      >
        →
      </button>
    </span>
    <span class="sep" role="separator" aria-orientation="vertical"></span>
    <span class="group">
      <span>device preview</span>
      <Dropdown
        ariaLabel="OS context"
        value={ui.contextId || OFF}
        {options}
        onchange={(id) => {
          ui.contextAuto = false;
          ui.contextId = id === OFF ? '' : id;
        }}
        onactive={(id) => (ui.contextPreview = id === null ? null : id === OFF ? '' : id)}
        title="Show the OS on top of the image, and warn where its text would be hard to read (O)"
      />
      <span class="monitors">
        <button
          class="tool"
          aria-label="Monitors"
          aria-pressed={monitors.on}
          title="Lay monitors over the image to see what each would show"
          onclick={() => monitors.toggle(ui)}
        >
          ▭▭<span class="name">monitors</span>
        </button>
      </span>
    </span>
    {#if handles}
      <span class="sep" role="separator" aria-orientation="vertical"></span>
      <span class="group">
        <span>{handles.label}</span>
        <Dropdown
          ariaLabel={handles.aria}
          value={editor[handles.key] ? 'on' : 'off'}
          options={[{ value: 'on' }, { value: 'off' }]}
          onchange={(v) => (editor[handles.key] = v === 'on')}
          title={`Show or hide the ${handles.label} on the image (N)`}
        />
      </span>
    {/if}
    <span class="sep" role="separator" aria-orientation="vertical"></span>
    <span class="group">
      <span>ui size</span>
      <Dropdown
        ariaLabel="UI size"
        value={ui.scale === null ? 'auto' : String(ui.scale)}
        options={SCALE_OPTIONS}
        onchange={setScale}
        title="Size of the panel and bars; auto follows the screen"
      />
    </span>
    <span class="sep" role="separator" aria-orientation="vertical"></span>
    <span class="zoom">
      <button
        class="icon"
        aria-label="Zoom out"
        title="Zoom out"
        disabled={!view.zoomed}
        onclick={() => onzoom(1 / ZOOM_STEP)}
      >
        −
      </button>
      <button
        class="fit"
        aria-label="Fit to window"
        title="Fit to window (0)"
        disabled={!view.zoomed}
        {@attach glow('fit')}
        onclick={() => view.reset()}
      >
        {Math.round(view.zoom * 100)}%
      </button>
      <button class="icon" aria-label="Zoom in" title="Zoom in" onclick={() => onzoom(ZOOM_STEP)}>+</button>
    </span>
    {#if onfullscreen}
      <span class="sep" role="separator" aria-orientation="vertical"></span>
      <button
        class="icon"
        aria-label="Full screen"
        title="Full screen (F)"
        onclick={onfullscreen}
        {@attach glow('fullscreen')}
      >
        <Glyph name="fullscreen" />
      </button>
    {/if}
  </div>
  {#if monitors.on}
    <MonitorsPanel {monitors} />
  {/if}
</footer>

<style>
  .statusbar {
    display: flex;
    position: fixed;
    left: 0;
    right: 0;
    bottom: 0;
    height: var(--statusbar);
    box-sizing: border-box;
    background: var(--panel);
    border-top: 1px solid var(--rule);
  }
  .statusbar.docked {
    left: var(--sidebar);
    border-left: 1px solid var(--rule);
  }
  /* Scrolls sideways when the groups don't fit; the frame stays put so the monitors popover isn't clipped. */
  .scroll {
    container: statusbar / inline-size;
    flex: 1;
    min-width: 0;
    display: flex;
    align-items: center;
    gap: 12px;
    height: 100%;
    box-sizing: border-box;
    padding: 0 12px;
    white-space: nowrap;
    overflow-x: auto;
    overflow-y: hidden;
    scrollbar-width: none;
  }
  /* Pinned at the left, outside the scrolling groups, so share and download are always in reach. */
  .output {
    flex: none;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 0 12px;
    border-right: 1px solid var(--rule);
    white-space: nowrap;
  }
  .share {
    position: relative;
    display: flex;
  }
  /* Above the button, on the bar's fixed frame (the scrolling groups would clip it); it takes no pointer. */
  .toast {
    position: absolute;
    left: 0;
    bottom: calc(100% + 8px);
    z-index: var(--z-popover);
    box-sizing: border-box;
    width: max-content;
    max-width: 30ch;
    padding: 5px 10px;
    /* Frosted: the wallpaper's colours show through, so it reads as light, not as another box. */
    background: rgba(27, 27, 26, 0.5);
    -webkit-backdrop-filter: blur(16px) saturate(1.4);
    backdrop-filter: blur(16px) saturate(1.4);
    border: 1px solid rgba(255, 255, 255, 0.16);
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
    color: var(--ink);
    white-space: normal;
    pointer-events: none;
  }
  .tick {
    color: var(--dim);
  }
  .format {
    display: flex;
    align-items: center;
    gap: 4px;
  }
  .label {
    margin-right: 2px;
  }
  .strong {
    color: var(--ink);
    border-color: var(--ink);
  }
  progress {
    width: 140px;
    accent-color: var(--ink);
  }
  .msg {
    max-width: 22ch;
    overflow: hidden;
    text-overflow: ellipsis;
    color: var(--dim);
  }
  .msg.error {
    color: var(--warn);
  }
  /* A bordered button, so it reads as something to press; the name shows where the bar has the room. */
  .tool {
    padding: 0 3px;
    color: var(--ink);
    border: 1px solid var(--dim);
  }
  .tool:hover,
  .tool[aria-pressed='true'] {
    border-color: var(--ink);
    background: var(--rule);
  }
  .tool .name {
    display: none;
  }
  /* The width of the scrolling groups at which every tool label fits (the output group is not part of it); measured by hand, so re-measure when adding or renaming items. */
  @container statusbar (min-width: 680px) {
    .tool {
      padding: 1px 8px;
    }
    .tool .name {
      display: inline;
      margin-left: 0.7ch;
    }
  }
  .group {
    display: flex;
    align-items: center;
    gap: 4px;
  }
  .count {
    color: var(--dim);
    font-variant-numeric: tabular-nums;
  }
  /* Dropdowns take the width of their value instead of shrinking to an ellipsis. */
  .statusbar :global(.dropdown) {
    flex: none;
    width: auto;
    min-width: 0;
  }
  .scroll > * {
    flex-shrink: 0;
  }
  .sep {
    align-self: stretch;
    width: 1px;
    background: var(--rule);
  }
  .spacer {
    flex: 1;
  }
  .zoom {
    display: flex;
    align-items: center;
    gap: 2px;
  }
  .fit {
    min-width: 5ch;
    text-align: center;
  }
</style>
