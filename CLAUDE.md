# maxhunt.dev — Portfolio Site

Personal portfolio for **Max Hunt** — design & product engineer turned full-time software developer. Lives at `maxhunt.dev` (maxhunt.design and maxhunt.engineer redirect to it), hosted free on **GitHub Pages** (repo: `git@github.com:max-hunts/maxhunt.git`, branch `master`). Display/brand name is **Max** (set in `src/consts.ts` `SITE.name`); the résumé file is still `public/Maxim_Hunt_Resume.pdf` (the formal document keeps the full name).

## Stack

- **Astro 7** (static output / SSG) — fully-rendered HTML per route for SEO, served as static files. No server runtime, so no cold boots and zero hosting cost on GitHub Pages. (Upgraded 5→7; needs Node ≥22.12.)
- **React 19** islands for interactivity (`@astrojs/react` v7).
- **Tailwind CSS 4** via `@tailwindcss/vite` (theme tokens in `src/styles/global.css`).
- **Astro View Transitions** (`<ClientRouter />` in `Base.astro`) for smooth cross-page fades; `Reveal.astro` re-inits its observer on `astro:page-load`.
- **@astrojs/sitemap** for `sitemap-index.xml`; `public/robots.txt` points to it.
- **Image optimization**: project images live in `src/assets/images/` and are optimized to WebP by `astro:assets`. `.astro` pages use `<Image>`; React islands get pre-generated optimized URLs (src + srcset) via `src/lib/images.ts` (`optimize()` / `resolveImage()`), which maps the `/images/foo.jpg` strings in content frontmatter to the imported assets.
- Page transitions: a **swipe-over** view transition (custom `::view-transition` keyframes in `global.css`).
- Fonts: Inter + JetBrains Mono (Google Fonts, loaded in `Base.astro`).
- Site config + social links centralised in `src/consts.ts` (used by SEO meta, JSON-LD, and CTAs).

### Why SSG, not SSR
GitHub Pages serves static files only — true per-request SSR is impossible there. For a portfolio all content is known at build time, so SSG produces the same crawler-friendly HTML with better performance. SEO goal = real content in the static HTML (verified: project titles + prose are in the built `dist/*.html`, no JS required).

### SEO
Per-page `<title>`/description/canonical + Open Graph + Twitter cards in `Base.astro`; site-wide JSON-LD `Person` (with `sameAs` → LinkedIn + GitHub); `robots.txt` + sitemap. Defaults pulled from `src/consts.ts`.
- **OG/Twitter image per case study** is built from the hero via `getImage()` in `work/[...slug].astro` (→ a real hashed `/_astro/*.jpeg`). Do NOT point OG at the raw `/images/*` frontmatter strings — those aren't public URLs (files live in `src/assets/`), so they 404 as social cards. Index/other pages fall back to `SITE.ogImage` (`/og.jpg`).

### Analytics (PostHog)
`src/components/Analytics.astro` injects PostHog, gated on `ANALYTICS.key` in `src/consts.ts` (empty key → renders nothing, so it's a safe no-op). The key is a **public, write-only** ingestion key (fine to commit). Region is **EU** (`https://eu.i.posthog.com`); switch `ANALYTICS.host` for US.
- **SPA pageviews**: init uses `capture_pageview: false`; we fire `$pageview` manually on `astro:page-load` (fires on initial load AND after every `<ClientRouter />` navigation). Without this, view-transition navigations wouldn't register as pageviews.
- **Interactions** come free from PostHog **autocapture** (clicks/inputs) — no per-element wiring. Geo (country/region/city) + `$ip` are enriched server-side on ingest; known bots are filtered by PostHog.
- Gotcha: **headless Chrome (the preview tool) is bot-flagged** by PostHog and may be hidden from default views — verify real events from an actual browser. The snippet loading `eu-assets.i.posthog.com/static/array.js` + a `POST …/i/v0/e/ → 200` confirms ingestion works.
- **Session replay is ON** (since Nov 2026): the project setting records with all inputs masked, 30-day retention; the snippet no longer sets `disable_session_recording: true` (that line used to override the project setting).
- **Filtering out Max:** a browser is internal if it has the `mh_internal=1` cookie on `.maxhunt.dev`, which **Board sets at every sign-in and app load** (`TRELLO_MARKER_COOKIE_DOMAIN` in the Board repo, `max-hunts/local-ai-trello-test`), so any browser where Max uses Board is covered automatically. Fallback for other browsers: visit any page with `?internal=1` (sets `localStorage.mh_internal`; `?internal=0` clears the flag and the cookie, though Board re-sets the cookie on its next load). Internal browsers are not session-recorded, and their person gets `$internal_or_test_user: true`, which the project's "Internal / Test users" cohort (id 168188, the test-account filter) excludes. `test_account_filters_default_checked` is on, so new insights exclude internal traffic by default. Authorized URLs: `https://maxhunt.dev` + `https://maxhunt.design`.
- **No consent banner, by decision (Max, Nov 2026)**: don't add one. Instead `/privacy` (`src/pages/privacy.astro`, linked from the index and case-study footers) is the privacy notice: what's collected, PostHog EU as processor, 30-day recordings, IPs discarded (`anonymize_ips` is on, so IP-based filtering is impossible), rights + ICO. Its button calls `posthog.opt_out_capturing()` / `opt_in_capturing()` (remembered per browser), and the snippet sets `respect_dnt: true`. Keep the page in sync if collection changes (e.g. new tools, retention). Flip `persistence` to `'memory'` for cookieless if compliance is ever needed.
- **maxhunt.design mirror:** while corporate filters (Cisco Umbrella etc.) block the new .dev domain, the `maxhunt-design-mirror` Cloudflare Worker serves the site on maxhunt.design instead of redirecting. The Board cookie is on `.maxhunt.dev` only, so a browser browsing the mirror is internal only after visiting `maxhunt.design/?internal=1` once.

### Motion & performance gotchas (important — hard-won)
- **Animate GPU properties only** (`transform`, `opacity`) for anything that runs during scroll or continuously. Animating `left` / `background-position` / `aspect-ratio` caused layout/paint jank.
- **Resize animations use the `padding-bottom` % hack, NOT `aspect-ratio`** — Safari does not *transition* `aspect-ratio`, so the frame would snap. Used in `ProjectIndex.tsx` preview and `Gallery.tsx`.
- The blueprint grid is a **static fixed full-screen layer** `.gridfx` (an empty div in `Base.astro`, `z-index:-1`, `transition:persist`): a faint dark-grey fill (`rgba(255,255,255,0.06)`) shown only through a uniform 32px 1px CSS `mask` of grid lines. **No animation, no colour** — deliberately plain (we went through coral/teal animated and scroll-coupled versions; the user landed on "just dark grey like the very beginning").
  - **Occlusion rule**: the solid background lives on `html` (`--color-bg`); `body` has NO background. `.gridfx` sits at `z-index:-1`; a solid `body` background would paint over it (this bug once showed the grid only at the very top).
  - History (don't reintroduce): animating the masked layer's colour/`background-position` repaints the whole layer every frame → laggy; a scroll-coupled glow felt "insane"; roaming glow blobs left black gaps. If motion is ever wanted again, crossfade **full-bleed** layers by **opacity only** (compositor-cheap).
- Page transitions: a cheap **opacity fade** via Astro `<ClientRouter />` (`::view-transition-*(root)` keyframes). A `translateX` swipe repainted the whole page → dropped frames. `prefetch` is enabled in `astro.config.mjs` so navigations feel instant.
- `FrameSequence.tsx` maps **whole-page scroll progress** to the frame index → frame 1 at top, last frame at bottom (spans 100% of scroll).
- `Shiba.tsx`: `client:only="react"` (SSR would render null → hydration mismatch); moves via `transform: translate3d` (GPU); gated ONLY to hover-capable devices — intentionally NOT gated on reduced-motion (it's an opt-in easter egg, matching the old page). Positioned **`absolute inset-x-0 bottom-0 z-[-1]`** — pinned to the page bottom (adds no height) and **behind the footer**, so it walks along behind it. Renders **dim/desaturated** (`opacity .4` + brightness/saturate filter) until hovered → full colour; while hovering (hearts flowing) the **cursor becomes `/shiba/bone.png`**.
  - **Interaction is cursor hit-testing, NOT DOM events** (hard-won): because the sprite sits at `z-[-1]` behind the footer/content, the page content is always stacked on top, so its `onMouseEnter`/`onClick` never fire (content eats the events) — the hover was silently dead. Fixed by hit-testing `getBoundingClientRect()` against `clientX/clientY` on the global `mousemove`, and handling the click on a global `click` listener; the container stays `pointer-events:none` so the invisible sprite never blocks real clicks. The bone cursor is set via `document.body.style.cursor` (inherited over the region) since the element itself can't own the cursor. Don't "fix" this back to element-level `onMouse*` handlers — they can't work while it's behind content. (The browser-preview tool can't verify this: its headless viewport is 0×0 so `getBoundingClientRect` is empty — test in a real browser.)
- **`prefers-reduced-motion: reduce` disables transitions/view-transitions** (global rule in `global.css`). The browser-preview tool *forces* reduced-motion, so motion can't be visually verified there — test in a real browser with Reduce Motion OFF, or Chrome DevTools → Rendering → "Emulate prefers-reduced-motion: no-preference".
- The logo (`public/logo.png`) was recoloured amber→coral **at the PNG level** via `sharp` (kept alpha, rewrote RGB), not a CSS filter.
- **Dev HMR has been flaky** (stale modules / global.css reload failures). When something looks wrong in dev but the production `build` is clean, restart the dev server (`pkill -f "astro dev"`, clear `node_modules/.vite` + `.astro`) before debugging further.

### Image interactions (islands)
Both the landing side-preview (`ProjectIndex.tsx`) and the case-study `Gallery.tsx` use an **aspect-ratio-animated frame**: aspect ratios are computed at build (from `ImageMetadata`) and passed in, so the frame resizes to fit the *whole* image (no crop) instantly with a CSS transition. The frame reserves space via `aspect-ratio`, which fixes the scroll-jump-to-top bug on image swap (the box never collapses to 0 height).

The landing preview renders **all hero layers once and crossfades via opacity** (no remount/redecode per hover) — this, plus serving small optimized WebPs, is what removed the dropped-frame jank when sweeping the cursor across projects. Hover swaps are **debounced ~90ms** (`previewHover` in `ProjectIndex.tsx`) so dragging across the list doesn't fire a swap per row; resize is `~260ms`, crossfade `~220ms`.

`FrameSequence.tsx` preloads its frames, then drives the displayed frame from React **state** (not by mutating `img.src`) — mutating the DOM node directly breaks because re-renders during preload reset it.

## Design language

Dark default, **coral accent** (`#FF6B3D`), "technical/engineering meets bold/playful": blueprint grid background, monospace metadata/labels, spec-sheet project cards, with animated entrances, hover reveals, and a side-preview pane. Motion is selective by default (respects `prefers-reduced-motion`). Theme tokens live in `@theme` in `src/styles/global.css` (`--color-accent`, `--color-bg`, etc. → Tailwind utilities like `text-accent`, `border-line`).

## Structure

```
src/
  content.config.ts          # 'projects' collection schema (glob loader, zod)
  content/projects/*.md       # one file per project (frontmatter + body prose)
  layouts/Base.astro          # HTML shell, SEO/OG/Twitter meta, fonts, canonical
  components/
    ProjectIndex.tsx          # island: landing filter + list + side-preview (opacity-crossfade layers)
    Gallery.tsx               # island: case-study gallery (thumb swap + lightbox, optimized imgs)
    FrameSequence.tsx         # island: scroll-driven + drag-scrub image sequence (guibe render)
    Shiba.tsx                 # island: cursor-following Shiba easter-egg (→ LinkedIn)
    Reveal.astro              # scroll-reveal wrapper (IntersectionObserver, re-inits on nav)
  consts.ts                   # site config: name, domain, email, linkedin, github, SEO defaults
  lib/images.ts               # resolve /images/* frontmatter paths → optimized WebP for islands
  assets/images/              # all project imagery (optimized at build by astro:assets)
  pages/
    index.astro               # landing (static hero + ProjectIndex island)
    work/[...slug].astro       # case-study template; special sticky FrameSequence layout when `sequence` set
  styles/global.css           # Tailwind import + @theme tokens + base styles + grid/glow + transitions
demos/
  polypaint/                  # SOURCE of the PolyPaint demo (Vite app, own package.json); builds into public/polypaint-demo
  gg-marketplace/             # SOURCE of the GG Marketplace demo (Vite app, own package.json); builds into public/gg-demo
public/
  polypaint-demo/             # committed build output of demos/polypaint (do not hand-edit)
  gg-demo/                    # committed build output of demos/gg-marketplace (do not hand-edit)
  guibe-sq/                   # 200-frame render sequence for the guibe page (0001..0200.jpg)
  shiba/                      # Shiba sprite frames (dog-*.png, heart, bone)
  logo.png  og.jpg            # on-page logo + social card image (static, unprocessed)
  CNAME                        # maxhunt.dev (REQUIRED — keep, or custom domain breaks)
  Maxim_Hunt_Resume.pdf, favicons
.github/workflows/deploy.yml  # build + deploy to GitHub Pages on push to master
.claude/launch.json           # dev-server config for the preview tooling
```

### Content model (`src/content/projects/*.md`)
Frontmatter fields: `title, tagline, category (software|product|engineering), type (mono code: WEB/HW/MECH/SIM/IND), year, role?, discipline?, tools?, collaborators[], skills[], status?, link?, hero (public path), heroLight?, heroContain?, gallery[{src,caption?}], featured, isNew, draft, order`. The markdown body is the case-study prose. **Adding a project = adding one `.md` file** + dropping images in `src/assets/images/`.

- **`link: "https://..."`** makes a **link-only entry** (an article published elsewhere, e.g. `security-edge.md`, the Gaia Family Medium post at `order: 7`). The index row and the side-preview CTA open the URL in a **new tab** (`target="_blank" rel="noopener noreferrer"`, a `↗` arrow instead of `→`), and **no case-study page is built**: `work/[...slug].astro` filters these out of `getStaticPaths`, so they are also absent from the `PROJECT nn / nn` numbering, the "next project" chain and the sitemap. The markdown body is unused. Without a `hero`, the side preview shows an icon tile labelled `TYPE · HOST` (same tile as "Private work"); add a `hero` and the image is used instead. `security-edge` uses the article's lead diagram (`security-edge-hero.png`, 1600x840, white background so `heroLight: true`). Medium gotcha: the article page answers scripts with a Cloudflare challenge, but the publication feed (`medium.com/feed/gaia-family`) lists each post's image ids, and `miro.medium.com/v2/resize:fit:2400/<id>` serves them. `index.astro` passes the bare hostname as `externalHost` on the `ProjectCard`.

- **`heroLight: true`** marks a hero that's a product shot on a **white/light background**. The case-study hero then renders **`object-contain`** (whole image, no crop — e.g. fixes the cut-off "GIZMO" wordmark) inside a **`.hero-fade`** wrapper, and the index side-preview gets the same radial **mask** — both fade the white edges into the dark page so it reads as a soft spotlight, not a hard white box (the chosen treatment over a light "pedestal" card). Set on `gizmo, wirelexx, clean, power`; dark heroes (hosthunt, guibe) leave it off.

- **`heroContain: true`** is for a **dark, full-bleed designed graphic** (e.g. a feature grid) that must be shown WHOLE: the hero renders at **natural aspect** (`w-full h-auto`, no fixed-height crop), with **no white fade** (don't use `heroLight` for dark images — its radial mask would vignette the corner cells). Set on `innovaby` (the SleepSafe grid). `object-cover` (the default) would clip the top/bottom rows.

- `skills[]` renders as **animated pills on the case-study page only** (`.skills .skill` in `work/[...slug].astro`): staggered pop-in + hover lift/tilt/fill. NOT shown on the index. Each pill gets a **stable colour from a 7-colour palette** (hashed from the skill name → `--c` inline var; `skillColor()` in the page frontmatter), so the row is multicoloured. Entries are a string or `{ name, kind: 'biz' }` (the `kind` carries semantic meaning but no longer drives colour; normalized by `src/lib/skills.ts`). Founder projects (hosthunt, innovaby) carry real non-tech skills — market research, GTM strategy, marketing, etc.

Current projects: `hosthunt` + `innovaby` (real content written from the source repos; their `isNew` tag was dropped in Nov 2026), plus migrated legacy: `power, gizmo, clean, wirelexx` (`fea` and `sportable` were removed from the site in Nov 2026). `order` controls index sorting.

- **PolyPaint** (slug `/work/polypaint`, `order: 13`, type `WEB3`, year 2022): the 2022 million-pixel NFT canvas, with a 2026 client-side demo (see "Hosted PolyPaint demo" below). Hero and gallery are real captures of the demo (`src/assets/images/polypaint-*.png`, all 2880x1800); captions say the chain is simulated and the art is seeded.

- **GG Marketplace** (slug `/work/gg-marketplace`, `order: 16`, type `WEB`, year 2020): the 2020 peer-to-peer marketplace prototype (public repo `max-hunts/gg-marketplace`), with a 2026 client-side demo (see "Hosted GG Marketplace demo" below). Hero and the `gg-*.png` gallery shots are captures of the demo; the `gg-before-*.png` shots are the original 2020 templates (all 2880x1800). The case study states no motive or backstory for the 2020 project because the repo records none: add that only from Max.

- **hostHunt** (`HostHunt`, slug `/work/hosthunt`): reverse-marketplace for stays — guests post requests, hosts bid. Content distilled from the private `max-hunts/HH` repo (React/Vite/Firebase/Stripe app). Hero/gallery from the real app banner + screenshots of the hosted landing.
- **Innovaby** (slug `/work/innovaby`): smart-crib **venture** (the company); its product/technology is **SleepSafe** (Pi CM4 crib, AWS coordinator, Telegram + Google Meet parent loop, nanny station). From the private `max-hunts/Innovaby-MVP` repo. Hero is Max's AI-generated dark **SleepSafe feature-grid** (`src/assets/images/innovaby-sleepsafe.png`, `heroContain: true` so the whole grid shows uncropped); the hand-built schematic (`innovaby-system.png`, rendered from `scratchpad/innovaby-diagram.html` via headless Chrome) is the second gallery shot.

### Hosted HostHunt demo (`public/hosthunt-app/`)
A self-contained static rebuild of HostHunt's UI (no backend) served at `/hosthunt-app/`, linked from the hosthunt case study via the `.landing-cta` button. Front-end-only concept (a "Concept demo" ribbon makes that explicit). Pages, all sharing `app.css`:
- `index.html` — marketing landing (own inline CSS; real `banner.jpg`).
- `dashboard/` — host dashboard (profile, stat tiles, upcoming + prospective guests).
- `properties/` + `properties/add/` — listings grid and the add-property form.
- `account/` — guest "my account" (profile, confirmed + pending trips).
- `request/` — the reverse-bid "post a request" form.
- Pages are **recreations** (not the real Vite app): the real app's dashboards are auth-gated + backend-driven, so they're rebuilt with sample data in the landing's design system (coral accent, their card structures). Listing images in `img/` come from the HH repo. Nav links wire the pages together; chip toggles use tiny inline JS.
- **Logo** = an SVG wordmark (`.brand` in `app.css`, duplicated inline on the landing): lowercase `hosthunt`, "host" in ink + "hunt" in coral, and the **o** in h-o-st is a coral disc holding a white house — the mark is built into the word (no separate icon + gap). Same disc-house is the favicon (`favicon.svg`). Sample personas are fictional (host **Eleanor Reed**, guest **Amelia Clarke**); **don't reintroduce "Maxim"** as a persona here.

### Hosted Polymarket Lab page (`public/polymarket-lab/`)
A static build of the **About page** from the private `max-hunts/pm-data-aggregator` dashboard (`services/dashboard/frontend/src/pages/About.tsx`), served at `/polymarket-lab/` and linked from the polymarket-lab case study via the `.landing-cta` button. It is a **build output** — don't hand-edit the hashed assets.
- Built from a patched copy of `About.tsx` (the pm repo itself is untouched): `react-router` `Link`s replaced with plain `<a>`s back to `/work/polymarket-lab/`, plus an amber **"archived snapshot"** banner under the top bar (the page's copy is as of early Aug 2026; the research concluded 22 Aug 2026).
- Standalone Vite entry that renders only `<About />` (no router, no API calls), `base: "/polymarket-lab/"`, Tailwind 3 with the dashboard's config.
- Dashboard shots `src/assets/images/pm-dash-*.png` (books grid, one book's page, positions + trade log, experiments table) are the **real dashboard code run on illustrative seed data** (the lab DB is archived offline on the panda): local Postgres migrated with the repo's alembic, seeded to match the documented book sizes/periods/final P&L, clock faked to 2026-08-14 so the 7 then-active books render as live. Individual trades are synthetic, so captions say "real UI, illustrative data". Seeder: scratchpad `pmdash/seed.py`. If the real dump is ever restored, recapture from it and drop the caveat.
- Gallery screenshots `src/assets/images/pm-ui-*.png` were captured from the same page at 2x. The dashboard's "What the data actually says" panel is intentionally NOT used as a gallery shot: its paper win rates were later shown to be fill-model artefacts (finding #12).

### Hosted PolyPaint demo (`public/polypaint-demo/`, source in `demos/polypaint/`)
A fully client-side rebuild of polypaint.io (2022, public repo `max-hunts/POLYPAINT.IO`), served at `/polypaint-demo/` and linked from the polypaint case study via the `.landing-cta` button. Visitors connect an in-page **Demo Wallet**, paint, buy and recolor pixels. **Nothing touches a real chain.** The selling point: the **original `Pixels.sol` bytecode runs in an in-browser EVM**, so reverts like "Pixel is already owned" come from the real contract.

- **Source is committed** in `demos/polypaint/` (Vite 8 + React 19 + TypeScript 7, its own `package.json` and `node_modules`). It sits outside Astro's `src/` and `public/`, and the root `tsconfig.json` excludes `demos`. Unlike the Polymarket page, the source is NOT in a scratchpad: keep it that way.
- **The build output is committed** in `public/polypaint-demo/` (CI builds only the Astro site). Rebuild with `npm run build:polypaint` from the root (`tsc --noEmit && vite build`, empties and rewrites the folder). Don't hand-edit the hashed assets. Base path is `/polypaint-demo/` (override with `POLYPAINT_BASE`).
- Dev: `cd demos/polypaint && npm install && npm run dev` (port 4330). `npm test` runs the 20 engine tests (node:test via tsx). `npx vite preview` serves the production build on 4331.
- **Layers** (each only talks to the one below it):
  1. `src/chain/` **node**, in a Web Worker that is lazy-loaded after first paint. `@ethereumjs/evm` 10 (`createEVM` + `runCall`, custom Common, chain id 137, Cancun) executes the bytecode from `contracts/Pixels.json` (the 2022 Truffle artifact, solc 0.8.10; `src/chain/pixelsArtifact.ts` is generated from it by `npm run gen:abi`). Around it is a deliberately minimal chain written here: a block every 2 s, FIFO mempool, 30M block gas limit, flat fees (25 gwei base + 5 gwei tip), sender recovered from the signed raw transaction, nonce/balance checks, intrinsic gas, receipts with a Besu-style `revertReason`, logs, the usual `eth_*` JSON-RPC plus dev methods `demo_info`, `demo_setBalance` (the faucet), `demo_setBots`, `demo_setFocus`, `demo_snapshot`, `demo_mine`. `bots.ts` is the simulated other buyers (a sprite every 10 to 30 s through the normal transaction path, mostly near the visitor's view).
  2. `src/wallet/` **Demo Wallet**: an EIP-1193 provider with three throwaway keys generated per visitor (kept in `localStorage`), connect/confirm screens, simulation before signing, real EIP-1559 signatures, a request queue with "Confirm all", an activity log. Account 3 ("Low balance", 2 POL) exists so the insufficient-funds path is easy to hit. Faucet refills to 1,000 POL. It is deliberately generic (no real wallet name or mark) and is never installed as `window.ethereum`.
  3. `src/dapp/` **dapp**: viem `createClient` + `custom(provider)` with individual actions (keep it that way: `createPublicClient`/`createWalletClient` add about 30 KB gzipped). It reads the canvas from contract events every block and writes with `mintMultiple` / `changePixelColourMultiple`, split into batches sized from measured gas (250 px per mint transaction).
  4. `src/canvas/` **canvas engine**: one `<canvas>`, a 1000x1000 `ImageData` patched by dirty rectangle, a requestAnimationFrame loop that only runs when something changed. React never renders per frame.
- **State format.** `demos/polypaint/public/seed.bin` (76 KB) is a gzipped header (JSON: accounts, owners, urls, block height) plus three per-pixel planes (owner index, RGB, url index). `src/chain/seed.ts` encodes/decodes it and must stay free of `@ethereumjs` imports (it is in the main bundle). In the node, seeded contract storage is **not** expanded into 230k map entries: `state.ts` subclasses `SimpleStateManager` and answers the four mapping slots (`_owners`=2, `_pixelColours`=11, `_pixelOwned`=12, `_pixelURL`=13, plus `_balances`=3) lazily from the planes through a keccak index built in slices after boot. Post-seed changes are saved as a compact **delta** (changed pixels, balances, nonces, block) in `localStorage` under `polypaint-demo:v1:chain`; other keys are `wallet`, `activity`, `prefs`, `head`. A delta carries the seed's id, so after a reseed old deltas are ignored and visitors start fresh.
- **Reseed:** `npm run seed:polypaint` (about 2 min). It deploys the contract in a Node instance of the same engine, mints the art with real `mintMultiple` transactions from 10 keyless dev accounts (currently 76,382 px in 477 transactions, block 352), writes `seed.bin`, then boots a second node from the file and checks every pixel through the contract's getters. `-- --quick` checks a 5% sample while iterating on art. The art (centerpiece: title, sunset, Shiba, PolyChess board, 2022 logo; plus generative scatter) is defined in `demos/polypaint/scripts/art/scene.ts`. Rebuild the demo afterwards.
- **Measured** (production build): first paint about 50 ms, canvas painted from the seed about 350 ms, chain ready under 1 s; about 480 KB total transfer (main JS 154 KB, worker 138 KB, seed 70 KB, fonts 110 KB; gzip sizes); no long tasks while panning or zooming. Gas: about 79k per minted pixel in a batch, about 100k with a short link, about 15k per recolor.
- **Checks** live in `demos/polypaint/e2e/` and need `playwright` resolvable: `flow.cjs` (23 desktop checks: connect, buy, revert on an owned pixel, insufficient funds, recolor, reload persistence, reset), `mobile-flow.cjs` (9 phone checks at 390x844), `perf.cjs`, `shots.cjs` (re-captures the case-study screenshots at 1440x900 @2x into `e2e/shots/`), `og.cjs`. They drive the page through `window.__polypaint` (`board`, `store`, `wallet`), a deliberate debug handle.
- Gotchas:
  - **The contract's quirks are kept on purpose.** `changePixelColour` ignores a new link when the stored one is `'/#'` (the placeholder the 2022 client sent for "no link") while still emitting the new URL in the event. The canvas mirror (`src/canvas/pixels.ts`) follows storage, not the event. The demo's own dapp sends `''` for "no link"; two seeded pieces carry `'/#'` so the bug is observable.
  - The seed is decoded from binary, never from a PNG through a canvas: Brave randomizes canvas readback, which would corrupt owner indices.
  - `ready` fires before the storage index is finished; the first transaction in the first second can take up to about 1 s longer.
  - The node patches the ethereumjs interpreter prototype to cache JUMPDEST analysis (about 5x faster `eth_call`). It is guarded: if a future ethereumjs moves the method, calls are only slower.
  - Receipts and logs are kept for the last 600 blocks (about 20 minutes).
  - Empty blocks are not snapshotted; the page stores the last seen block (`head`) so the block counter does not step back after an idle reload.
  - Layout: the wallet popup and the basket share one right-hand flex column; the wallet never shrinks (its Confirm button must stay visible), the basket below it scrolls. On phones both become bottom sheets and the wallet sheet sits above the basket sheet.
  - Motion follows the site rule: only `transform` and `opacity` are transitioned or animated.
  - Demo UI copy and the case study use American spelling ("color", "recolor"); contract identifiers keep their original `Colour`.
  - `demos/polypaint/package.json` `overrides` force `ws` 8.23.4+ (security fixes, Dec 2026) because `viem` pins an older exact version. `ws` is not in the browser bundle. Remove it once `viem` pins 8.23.4 or later.
  - Never copy keys or RPC URLs from the 2022 repo (its `server/index.js` hard-codes a node URL containing an API key).
  - The case study does not quote the 2022 mainnet contract address: it could not be checked on Polygonscan from the cloud sandbox. Verify it before adding it.

### Hosted GG Marketplace demo (`public/gg-demo/`, source in `demos/gg-marketplace/`)
A fully client-side rebuild of GG Marketplace (2020, public repo `max-hunts/gg-marketplace`: Express + EJS + Firebase Auth / Realtime Database / Storage + nodemailer), served at `/gg-demo/` and linked from the gg-marketplace case study via the `.landing-cta` button. Visitors pick a demo account and play the whole loop: list an item, approve it as the admin, request it as a buyer, read the email as the seller. **No Firebase, no server, no real email.** The selling point: the **2020 API is ported, not reinvented** (same routes, request and response shapes, error strings), and the UI is new.

- **Source is committed** in `demos/gg-marketplace/` (Vite 8 + React 19 + TypeScript 7, its own `package.json` and `node_modules`; the root `tsconfig.json` excludes `demos`). **The build output is committed** in `public/gg-demo/` (CI builds only the Astro site). Rebuild with `npm run build:gg` from the root (`tsc --noEmit && vite build`, empties and rewrites the folder). Don't hand-edit the hashed assets. Base path is `/gg-demo/` (override with `GG_BASE`).
- Dev: `cd demos/gg-marketplace && npm install && npm run dev` (port 4340). `npm test` runs the 19 API tests (node:test via tsx). `npx vite preview` serves the production build on 4341.
- **Layers:**
  1. `src/backend/` **the ported server**, free of DOM and React so it runs in Node tests. `server.ts` is the port of the original `server.js`: the page routes (`home`, `search`, `product`, `myProducts`, `myProduct`, `adminReview`, `userProfile`) return exactly what the EJS templates were given, and the eleven POST endpoints answer `{ success, error }`. `db.ts` is the Realtime Database stand-in (one JSON tree, Firebase-style push ids, a change counter). `mail.ts` is the nodemailer stand-in (an outbox; each account's inbox is the mail addressed to it). `seed.ts` holds the fictional people, the 25 listings and the four sign-in accounts.
  2. `src/app.ts` **page singletons**: the backend on `localStorage`, the session (which demo account is signed in, read mail, guide progress), toasts, the hash router, and picture resolution (the Storage stand-in). Reads are synchronous calls into the server; writes go through `call()`, which adds a 260 to 500 ms delay so "Sending..." states are visible.
  3. `src/ui/` **the new interface**: `Shell.tsx` (demo bar, header, account switcher, inbox drawer, guide bar, toasts), `pages.tsx` (home, search, listing, profile), `seller.tsx` (sell form, my listings, manage, edit, admin queue, registration).
  4. `src/art/products.ts` **illustrations**: 28 flat SVG pictures as plain strings (25 seeded listings plus 3 samples offered on the sell form), plus initials avatars. The original listings and photos lived in Firebase and are gone, so everything visible is made for the demo.
- **Three deliberate differences from the 2020 server** (documented at the top of `server.ts`, each with a test, and described in the case study): `new-product-api` takes the owner from the token instead of the request body; `update-product-api` writes only the five editable fields (the original wrote anything, so a seller could set `status: "on-sale"` and skip review); a bad token answers "invalid auth token" instead of throwing. Everything else is kept, including quirks: stock is never decremented, the admin is one hard-coded uid, `price` and `stock` are strings, every listing has `id: 999`.
- **State.** Keys under `gg-demo:v1:` in `localStorage`: `db` (the whole tree, tagged with `SEED_ID`), `mail`, `uploads` (photos shrunk to 720 px JPEG data URLs), `session`. Bump `SEED_ID` in `seed.ts` when the seed changes: saved state from an older seed is discarded. Seed listing keys are push ids minted from 2020 timestamps, so a visitor's listings always sort after them.
- **The guide** is a slim bar docked to the bottom (`Guide` in `Shell.tsx`), not a floating panel: a floating one covered page content (the e2e run caught it sitting on a button). It derives its four steps from state (the visitor's listing key, that listing's status, the request mail id, whether it was read) and shows a hint instead of a jump button when the visitor is already the right account on the right page.
- **Checks** live in `demos/gg-marketplace/e2e/` and need `playwright` resolvable: `flow.cjs` (48 desktop checks through the UI: browse, search, the four-step loop, manage, ownership 404s, registration, photo upload, reload persistence, reset), `mobile-flow.cjs` (11 phone checks at 390x844), `shots.cjs` (re-captures the case-study screenshots at 1440x900 @2x into `e2e/shots/`). They use `data-testid` attributes and `window.__gg` (`backend`, `server`, `session`, `ui`), a deliberate debug handle.
- **Before shots** (`gg-before-*.png`): `GG_REPO=/path/to/gg-marketplace npx tsx scripts/before-shots.ts` renders the **original, untouched** EJS templates, CSS, fonts and client scripts from a checkout of the 2020 repo, feeding them the ported server's page data, with the Firebase SDK stubbed in the page (auth reports Tom as signed in, Storage resolves to the demo's illustrations). So they are the real 2020 UI with 2026 seed data, and captions say so. The repo's committed `js/fAuth.js` and `js/fdb.js` are empty (the minified builds were never checked in), so the script serves the `.src.js` files in their place.
- Gotchas:
  - Everyone in the demo is fictional, with `@example.com` addresses. The admin persona is "Robin Hale"; don't reintroduce the real 2020 admin uid or the `dev@dev.dev` address into the demo.
  - Prices stay in pounds and cities stay British: the 2020 footer reads "GG Sales UK". Demo UI copy and the case study use American spelling.
  - The font is Nunito (the 2020 CSS used it too), latin subset only, loaded by a hand-written `@font-face` in `app.css` because the fontsource variable package has no per-subset stylesheet.
  - Motion follows the site rule: only `transform` and `opacity` are transitioned or animated.
  - Measured (production build): about 140 KB total transfer (JS 92 KB, CSS 6 KB, font 39 KB; gzip sizes for the first two).
  - The original Firebase project could not be reached from the cloud sandbox (its hosts are blocked by the network policy), so nothing here claims the 2020 site is or is not still live.

## Commands
- `npm run dev` — dev server (port 4321; also via the preview tool's `astro-dev` launch config).
- `npm run build` — static build to `dist/`.
- `npm run preview` — serve the built `dist/`.
- `npm run build:polypaint`: rebuild the PolyPaint demo into `public/polypaint-demo/` (run `npm install` in `demos/polypaint` first).
- `npm run build:gg`: rebuild the GG Marketplace demo into `public/gg-demo/` (run `npm install` in `demos/gg-marketplace` first).
- `npm run seed:polypaint`: regenerate the demo's seeded canvas (`demos/polypaint/public/seed.bin`), then rebuild the demo.

## Deployment
GitHub Actions (`.github/workflows/deploy.yml`) builds and deploys `dist/` on push to `master`. **One-time setup required:** in repo Settings → Pages, set **Source = "GitHub Actions"** (it was previously serving the `/docs` folder). The `public/CNAME` keeps the custom domain.

## Legacy (`_legacy/`)
The previous site is archived for reference (not served, not built):
- `index.html` — old Webflow export (jQuery + Bootstrap 4 + GSAP/ScrollMagic + Jssor). Source of truth for migrated project copy.
- `docs/` — build output of the prior Vite "coming soon" page (cursor-following Shiba). Its source (`comingsoon_react_src/`) was deleted in Nov 2026 to clear Dependabot alerts; git history has it.
- `guibe-sq/` (200-frame scroll sequence), `encoded_MAX.mp4`, old PDFs, `css/`, `js/`.
- Note: legacy HTML image refs are broken in the archive because `Images/` moved to `public/images/`; git history has the working version.

## Conventions / gotchas
- Keep `public/CNAME` = `maxhunt.dev`.
- `package.json` `overrides` force `css-select` 7, `css-what` 8.1+ and `domutils` 4.1+ (security fixes, Dec 2026) because `svgo` 4.1.0 (via Astro) still asks for the vulnerable majors. Remove them once Astro's `svgo` depends on `css-select` ^7 itself. Don't run `npm audit fix --force`: it downgrades Astro to 5.
- Content frontmatter still references images as `/images/foo.jpg` strings, but those files now live in `src/assets/images/` — `src/lib/images.ts` maps the string back to the imported asset. If you add a project image, drop it in `src/assets/images/` (NOT `public/images`, which no longer exists).
- The guibe scroll/drag frame-sequence is implemented (`FrameSequence.tsx` + `sequence` frontmatter on `guibe.md`, frames in `public/guibe-sq/`). Reuse it on any project by adding a `sequence` block.
- `Shiba.tsx` is gated to pointer (`hover: hover`) devices with motion allowed — it won't render on touch or under `prefers-reduced-motion` (so it's invisible in the preview tool, which emulates reduced-motion).
- `SITE.linkedin` in `src/consts.ts` is confirmed: `https://www.linkedin.com/in/maxim-hunt-deseng/` (feeds the hero CTA, the Shiba click target, and JSON-LD `sameAs`).
- On-page logo is `public/images/LOGO-2.png` (the legacy amber `(X)` mark, also the favicon source).
- Mixed-case/`!` filenames exist in legacy assets — quote paths.
