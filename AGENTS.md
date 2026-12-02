# AGENTS.md — MateDial Landing Page

## Project goal

MateDial is a **cloud outbound dialer built on Vicidial infrastructure**. This
repository is its **marketing landing page**: a single, conversion-focused page
that explains the product (power / preview / predictive dialing, caller ID
rotation, CRM sync, live floor management) and drives visitors to book a
discovery call.

The page ships in English. It is a static marketing site — no auth, no database,
no server-side rendering logic beyond Astro.

## Stack

- **Astro 7** (static site, `.astro` components)
- **Tailwind CSS v4** via `@tailwindcss/vite` (no `tailwind.config.*` — config
  lives in CSS with `@import "tailwindcss"`)
- **TypeScript** strict (`astro/tsconfigs/strict`)
- Node `>=22.23.4`

## Commands

```sh
npm install          # install dependencies
astro dev            # start dev server (localhost:4321)
astro dev --background   # start in background
astro dev stop|status|logs
npm run build        # production build to ./dist
npm run preview      # preview the build
```

When starting the dev server, prefer background mode so the session stays usable.

## Structure

```
public/                     static assets served from /
src/
  components/
    NavBar.astro            sticky header + mobile menu toggle (inline <script>)
    FooterComponent.astro   footer: resources + company links
    index/                  one section per landing-page block
      Hero.astro
      TrustMarquee.astro
      SeatLedger.astro
      PlatformBento.astro
      FloorQuotesMarquee.astro
      SuccessStoryBanner.astro
      VideoProofGrid.astro
      DiscoveryCloser.astro
      StickyMobileCta.astro
  layouts/Layout.astro      <html> shell, head/meta, NavBar + <slot />
  pages/index.astro         composes all sections in order
  styles/global.css         Tailwind import + brand CSS variables
```

Section order in `src/pages/index.astro` is the page flow — keep it intentional:
Hero → Trust → Metrics → Platform → Testimonials → Success story → Videos →
Discovery CTA → Footer → sticky mobile CTA.

## Brand & design conventions

Design tokens live in `src/styles/global.css`:

| Token | Value | Use |
| --- | --- | --- |
| `--color-primary` | `#0052B4` | primary blue, main CTAs |
| `--color-secondary` | `#E65C2E` | orange accent, eyebrow labels |
| `--bg-canvas` | `#FDF7F2` | warm page background |
| `--bg-surface` | `#FFFFFF` | cards / sections |
| `--accent-blue-soft` | `#D3E3FD` | soft blue fills |
| `--accent-orange-soft` | `#FCE4D8` | soft orange fills |
| `--text-main` | `#1E293B` | headings / body |
| `--text-muted` | `#64748B` | secondary text |
| `--border-subtle` | `#E2E8F0` | borders |

Existing components inline the hex values (`bg-[#0052B4]`, `text-[#1E293B]`,
etc.) rather than `var(--token)` / Tailwind theme colors. **Follow the local
pattern when editing an existing component**; when adding something new, prefer
the CSS variables or a shared utility so the palette stays in one place.

Other conventions:

- Max content width `max-w-[82rem]`; horizontal padding `px-5 lg:px-8`.
- Rounded pills for CTAs (`rounded-full`), large card radius `rounded-[22px]`+.
- Uppercase, tight-tracking, heavy-weight headings; small uppercase eyebrow
  labels in orange (`#E65C2E`).
- Sections use `aria-labelledby` / `aria-label` and sensible heading ids.
- Decorative blobs and oversized glyphs are marked `aria-hidden="true"`.
- Interactive targets are at least 44px tall; sticky mobile CTA is `md:hidden`.
- Images use explicit `width`/`height` plus `loading="lazy" decoding="async"`.
- Component props are typed with a local `interface Props` and destructured with
  defaults in `Astro.props`, so every section is reusable/overridable from
  `index.astro`.

## Content & voice

- Audience: real-estate agents, teams, and call floors.
- Tone: direct, operator-to-operator, concrete numbers (lines per agent, caller
  IDs per seat, drop rate, contacts/hour). Avoid generic SaaS filler.
- Primary CTA everywhere: **Schedule a discovery call** → `/pricing`
  (the `DiscoveryCloser` section lives on the home page, but all CTAs route to
  the pricing page).
- Metrics and pricing claims are specific (e.g. "14 lines per agent on Standard",
  "100 caller IDs per seat", "<3% drop rate", "$0 per-minute"). When changing a
  claim, keep it consistent across `Hero`, `SeatLedger`, and `PlatformBento`.

## Known current state / TODO

This repo is mid-rebrand and content is still sourced from the previous product
identity. Before launch:

1. **Brand migration:** several sections and the footer still say "Enzo Dialer"
   / "Callscenter" / `@enzodialer.com` (Hero, FloorQuotesMarquee, SuccessStoryBanner,
   VideoProofGrid, DiscoveryCloser, FooterComponent). Consolidate on **MateDial**.
   `NavBar` and `Layout` title already say MateDial.
2. **Missing images:** `TrustMarquee` and `VideoProofGrid` reference
   `/assets/*.webp|jpg`, but `public/assets/` does not exist. `src/assets/` is
   empty. Add the assets or switch to imported Astro images.
3. **Vicidial positioning:** the goal is a Vicidial-based dialer, but copy
   currently avoids naming the underlying infrastructure. Decide whether to
   mention Vicidial (or its benefits: open infrastructure, admin control) and
   keep terminology consistent.
4. **Footer/legal:** resource and legal links are placeholder anchors (`#...`).
5. No tests, linter, or prettier config in the project; `astro check` is the
   closest validation available.

## Do not

- Do not add a component library or framework integration (React/Vue/Svelte)
  unless requested — this site is intentionally plain Astro + Tailwind.
- Do not introduce a `tailwind.config.js`; Tailwind v4 is configured through CSS.
- Do not commit secrets or analytics keys.
