# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Writing Style

Do not use the em dash ("—") to connect sentences or clauses.

## Commands

```bash
mdbook serve   # local dev server with live reload
mdbook build   # build static site to book/ directory
```

Requires mdBook 0.5.2 (`cargo install mdbook --version 0.5.2`). Output goes to `book/` (gitignored). GitHub Actions auto-deploys to GitHub Pages on push to `main`.

## Architecture

This is a personal portfolio/blog built with [mdBook](https://rust-lang.github.io/mdBook/).

- `src/`: all Markdown content
- `src/SUMMARY.md`: defines navigation structure and page order (must be updated when adding/removing pages)
- `book.toml`: single config file; uses custom `theme/` directory and `additional-css = ["theme/flowcharts.css"]`
- `theme/head.hbs`: injects Umami analytics tracking script into every page
- `theme/flowcharts.css`: shared styles for static HTML/SVG flowcharts (supports all mdBook light and dark themes)

To add a new article: create a `.md` file in `src/`, then add an entry to `src/SUMMARY.md`.

## Flowchart Style (Static Multi-Diagram Default)

Always use **static, inline HTML/SVG flowcharts** directly inside Markdown. Do **not** build auto-running animated flowcharts or embed `*-sim.html` iframes for diagrams.

When a system goes through multiple stages or before/after states, split it into **multiple stacked static diagrams** inside a `.fc-stack` container so readers can scan and compare every state at their own pace without controls or timers.

Shared classes live in `theme/flowcharts.css` and automatically adapt to all mdBook themes (`light`, `rust`, `coal`, `navy`, `ayu`).

### Rules for Raw HTML Flowcharts in Markdown
- **No blank lines inside a `<div class="fc-stack">...</div>` block.** CommonMark ends HTML blocks at blank lines.
- **Prefix all SVG `<marker id="...">` attributes per page** (for example `cs-arr-acc`, `cr-arr-hit`). mdBook concatenates all chapters into `book/print.html`, so duplicate marker IDs collide.
- **Fit within 750px width** (`--content-max-width` in mdBook). Use `viewBox="0 0 720 H"` for inline static SVGs (`class="fc-svg"`).

### Pattern 1: Multi-Step / Before-After Cards (`.fc-stack`)
Use `.fc-box` cards stacked in chronological or Before/After order, each with a `.fc-head` (uppercase `.fc-title` + semantic `.fc-badge`) and a horizontal `.fc-flow` of `.fc-node` boxes connected by `.fc-arrow` SVGs:

```html
<div class="fc-stack">
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">1. Before: Problem State</div>
      <span class="fc-badge miss">Status: MISS</span>
    </div>
    <div class="fc-flow">
      <div class="fc-node">
        <div class="fc-t">Source Node</div>
        <div class="fc-s">monospace detail</div>
      </div>
      <div class="fc-arrow">
        <div class="fc-albl">edge label</div>
        <svg width="56" height="14" viewBox="0 0 56 14"><line x1="0" y1="7" x2="47" y2="7" stroke="var(--fc-miss)" stroke-width="1.8"/><polygon points="56,7 46,2 46,12" fill="var(--fc-miss)"/></svg>
      </div>
      <div class="fc-node dec miss">
        <div class="fc-t">Decision / Highlight</div>
        <div class="fc-s"><span class="fc-bad">outcome</span></div>
      </div>
    </div>
  </div>
</div>
```

Use `.fc-subrow` with `.fc-subhead` inside a `.fc-box` when a single stage has a secondary asynchronous/follow-up flow (such as a background worker or next request).

### Pattern 2: Static Sequence or Architecture SVG (`.fc-svg`)
For multi-actor exchanges (like client-server cookie syncing) or fan-out topologies (like proxy routing or event-loop queues), place a static `<svg class="fc-svg" viewBox="0 0 720 H">` inside a `.fc-box`, using the CSS variables (`var(--fc-node)`, `var(--fc-dec)`, `var(--fc-acc)`, `var(--fc-hit)`, `var(--fc-miss)`, `var(--fc-fly)`) and text classes `.st-t`, `.st-s`, `.st-lbl`, `.st-lbl.strong`.

### Pattern 3: Static Bit Arrays and Bitset Matrices
- **Bit arrays** (for example Bloom filters): use `.fc-bitgrid` with `.fc-bit` cells (`.one`, `.hl-acc`, `.hl-hit`, `.hl-miss`, `.hl-fly`).
- **Bitset matrices** (for example bitwise filtering): use `.fc-mgrid` with `.fc-mrow` rows (`.res`, `.final`) and `.fc-mbits` / `.fc-mb` cells (`.hdr`, `.one`, `.exc`, `.win`).

### Semantic Colors (`theme/flowcharts.css`)
- Neutral node: `.fc-node` (`--fc-node` / `--fc-node-b`)
- Decision or store highlight: `.fc-node.dec` (`--fc-dec` / `--fc-dec-b`)
- Normal / active flow: `acc` (`--fc-acc`, blue)
- Positive / hit / after state: `hit` (`--fc-hit`, green)
- Negative / miss / bottleneck / before state: `miss` (`--fc-miss`, orange)
- Async / batch / collision / GC mark: `fly` (`--fc-fly`, purple)

### Pattern 4: Simple Vertical Linear Pipeline (Standalone)
For simple single-track pipelines (like `src/geodata.md`), a centered flex column with down-arrow SVGs is still fine:
```html
<div style="display:flex;flex-direction:column;align-items:center;font-family:system-ui,sans-serif;margin:24px 0;">
  <div style="background:#f5f5f5;border:1.5px solid #c0c0c0;border-radius:6px;padding:9px 20px;text-align:center;font-size:13px;color:#2d2d2d;">Node label</div>
  <div style="display:flex;justify-content:center;margin:3px 0;"><svg width="14" height="20" viewBox="0 0 14 20"><line x1="7" y1="0" x2="7" y2="13" stroke="#c0c0c0" stroke-width="1.5"/><polygon points="7,20 2,12 12,12" fill="#c0c0c0"/></svg></div>
  <div style="background:#f5f5f5;border:1.5px solid #c0c0c0;border-radius:6px;padding:9px 20px;text-align:center;font-size:13px;color:#2d2d2d;">Next node</div>
</div>
```
