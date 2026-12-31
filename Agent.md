# Agent.md

Rules and notes for any agent working in this repository. Read this first and keep it up to date.

## What this is

The **Business** plan (₹22,000) of Arogya Medico: a frontend-only sample website for chemists and medical stores in Uttar Pradesh, shown to shop owners to sell them a website. One made-up chemist in Lucknow is built four ways, one repository for each price plan. This one is graphite, IBM Plex Sans, signal green. React 19, TypeScript, Vite 8. English only. No backend. Part of the freelance portfolio (`Aman-0402/freelancer`) and the leads dashboard (`Aman-0402/business`).

- **Live:** https://aman-0402.github.io/ArogyaMedico-Business/
- **The four plans:** `ArogyaMedico-Starter`, `ArogyaMedico-Basic`, `ArogyaMedico-Business`, `ArogyaMedico-Premium`. The older `ArogyaMedico` repository is only the page that compares them (https://aman-0402.github.io/ArogyaMedico/) and forwards the old addresses.
- This repository holds the Business plan. The others are `ArogyaMedico-Starter`, `ArogyaMedico-Basic`, `ArogyaMedico-Premium`.

## What it holds

Nineteen pages (the twelve of Basic plus care pages by condition, a refill club, privacy and returns) and a working dashboard at `#/admin` (user `admin`, password `arogya123`): today's numbers in charts, stock, orders, expiry watch, supplier record, refill reminders, an interactive phone preview and a how-it-works guide. The data is made up and is kept in the browser only.

- The dashboard sits at `#/admin`, outside the page count. The dashboard data layer is `src/business/db.ts` (localStorage key `arogya-business-db-v1`). A real shop needs a real backend in its place before real orders are taken.

## Rules

- **Commit and push after every change.** Conventional commits (`feat:`, `fix:`, `content:`, `style:`, `chore:`). No Co-Authored-By trailer.
- Keep `noindex` on every page. No real business names, prices, photos or people. No invented reviews. No online payment. Pictures are drawn in code.
- Never list or take orders for Schedule H1, narcotic, psychotropic or Schedule X medicines. Schedule H items are marked Prescription needed.
- No cure promises, no results claims, no before-and-after. The site is general information, not medical advice.
- Content width at most 1450px. Very good at 390px with a menu button. No sideways scroll from 320 to 2560px. Respect `prefers-reduced-motion`. The Home page has no 3D on any screen: it is a chemist's counter (stock strip, Rx stamp, refill calculator, licence plate), not a showpiece.
- Every source file keeps the `/*! ... */` copyright block (an HTML comment in html). Put it on every new file.
- Format with `npx prettier --no-semi --single-quote --print-width 140` only on files you changed.
- Run `npm test`, `npm run check`, `npm run build` before each push. Preview needs `npx vite preview --base /ArogyaMedico-Business/`.
- A visually hidden element (`.sr`) inside a `.scroll` table wrapper needs the wrapper to be `position: relative`, or it escapes the clip and widens the page on phones.
- `src/shared` is a copy: the other three plan repositories have the same files. A change there should be made in all four, or noted here as a difference.
- This plan keeps its own look: graphite, IBM Plex Sans, signal green. Do not borrow the look of another plan.
- The footer ends with the domain line: "On a real site you buy your own domain, in your own name and with your own ID, for the years you choose. The domain, its renewals and any legal matter about it are yours, not ours." (same meaning as `DOMAIN_NOTE` in the freelancer repo's `src/content/packages.ts`; owner's words, 2026-12-31). Keep it in the footer of every page and in any new demo built from this one.

## Map

| Path | What |
|---|---|
| `index.html`, `404.html` | The page and the not-found page. Both carry `noindex` |
| `src/business/` | `src/business/App.tsx` (the 19 pages), `Admin.tsx` (tabs are routes, `#/admin/<tab>`), `Overview.tsx` (the Today page and the phone preview), `HowItWorks.tsx` (flow diagrams), `db.ts`, `Home.tsx` (the home page), `Strip.tsx` (the stock shelf drawn as a foil blister strip), `useHeaderHide.ts`, `business.css` |
| `src/shared/data.js` | The made-up shop, licence, pharmacist, rules, stock list (40 items), branches, the four plans and the plan guide text. `CHOOSER_URL` and each plan's `url` are here |
| `src/shared/sitemap.js` | The one list of pages for each plan, the dashboard page and the menus. Plan cards, the plan guide, footers and tests read it |
| `src/shared/logic.js` | Open status, weekly-update check, expiry, search, alternatives, prices, order message, refill plan. Tested in `test/logic.test.mjs` |
| `src/shared/ui.tsx` | `useNow`, `useRoute`, `QrCode`, `Avatar`, `store`, `use3D` (shared copy, unused here) |
| `src/shared/PlanGuide.tsx` | The "What this plan includes" page and the ribbon on top |
| `vite.config.ts` | Base `/ArogyaMedico-Business/` on build, the content security policy tag, font preloads |
| `recover.ts` | Reloads once by itself if a deploy removed the files an old cached page asks for |

## What the Uttar Pradesh rule asks (December 2026, secondary sources)

The state drug regulator (FSDA) directs every retail pharmacy to run a public website with its name and drug licence number, the licence holder's name and address, the premises address, the pharmacist's name, registration number and picture, and a stock list updated every week. The website address is shown at the billing counter. This plan carries all of it. Written from secondary reports in December 2026; a real shop should read the order itself.

## Making a real shop's site from this

1. Replace everything in `src/shared/data.js` with the shop's real details, licence numbers and pharmacist. Remove "(sample)" labels.
2. Replace the drawn pharmacist (`Avatar`) with the pharmacist's own photo.
3. Update `base` in `vite.config.ts`, the `og:url` and `og:image` links, and the workflow if the repository name changes.
4. Remove `noindex`. Add the shop's real stock list and keep the weekly date honest (the samples show the latest Monday).
5. Where this plan has a dashboard, replace the browser-stored data layer with a real backend before real orders are taken.

## Progress

- 2026-12-30: this plan moved into its own repository, with its own address, workflow and docs. Plan sizes: Starter 5 pages, Basic 12, Business 19 and a dashboard, Premium 23 and a group dashboard. Lighthouse on the built site: accessibility and best practices 100, layout shift 0.
- 2026-12-31 (earlier, replaced by the entry below): three stock photos under the Home hero (`.photo-band`) and a pharmacist portrait for the licence spots (`Avatar` in `src/shared/ui.tsx` now draws `public/photos/pharmacist.webp`). Photos are Pexels stand-ins credited in `PHOTOS.md`; keep brand names and logos out of frame (the first counter photo showed a store badge and was swapped) and keep the footer line that says they are stock images. The dashboard stays full width.
- 2026-12-31: Home redesigned as a chemist's counter after the owner found the 3D bars and the generic hero wrong for a pharmacy. `three` was removed. The hero is "Check the shelf before you walk over" with search and a **foil blister strip** (`Strip.tsx`): one pocket per medicine, full pill in stock, half pill running low, dashed empty pocket out of stock; tapping a pocket shows the medicine and Add to my order. Then three ways to get medicine (dashed perforation columns), a prescription band with a CSS "Rx checked by the pharmacist" stamp, care corners, an inline refill calculator, a licence plate in Plex Mono beside the pharmacist card, and a structured footer licence block. The header is light and hides on scroll down (`useHeaderHide`); phones get a quick bar (call, WhatsApp, My order) and a body-scroll-locked menu sheet. The class for the prescription band is `.rxband` (the old `.rx` is the small "Prescription needed" badge: do not reuse it). The `.photo-band` and `delivery.webp` were dropped. Basic keeps its own 3D strip.
- 2026-12-31: phone pass (the owner said most visitors open the site from a phone). `src/shared/phone.tsx` and `phone.css` are a shared copy (Starter, Basic, Premium and Business have identical files; the chooser has no shop kit): `useHeaderHide` (the header slides away on scroll down, returns on scroll up, at the top and on focus; add `hideClass(head)` to the header class and `onFocusCapture={head.show}`), `useSheet` (page behind the menu is locked, Escape closes), `ContactTiles` (call, WhatsApp, directions: at the top of the phone menu sheet and above the footer), `QuickBar` (call, WhatsApp, order or directions pinned to the bottom of a phone), `Plates` and `FootLicence` (licence and registration numbers each in a mono block), and `use3DEverywhere` (3D at once on wide screens with a mouse; on a phone a lighter renderer after the first touch or scroll, so the first paint and Lighthouse stay fast; `lightRenderer()` gives pixel ratio 1.5 and low power). Whole boxes are links: the box gets `kit-card`, its main link gets `stretch`, and a link with a `translate` or `scale` on hover or press would shrink the tap area, so `a.stretch` resets both. Each look's menu sheet rules use `.head nav a` selectors that also hit the tiles, which is why the tile rules are written `.kit-tiles.kit-tiles a`. A column flex menu with `flex-wrap: wrap` and a max height wraps into a second column: set `flex-wrap: nowrap` in the phone block.
- 2026-12-31: first-layout cost cut. Lighthouse on the live site showed Style & Layout of 630 to 1,020 ms and Total Blocking Time up to 1,480 ms, about twice the other Arogya looks. A cold trace at 4x CPU slowdown showed one `Layout` of about 600 ms over all 771 layout objects, with no single hot spot: hiding any one section, the fonts, the images or the SVG changed nothing, and a warm relayout of the settled page takes only 40 ms, so the cost is simply the first layout of everything at once. Fix: the six Home sections under the hero and the footer carry `content-visibility: auto` with `contain-intrinsic-size: auto` (class `.below` and `.foot` in `business.css`), so the first layout covers only the header and hero (about 350 objects). Biggest layout 617 to 206 ms in the lab; Style & Layout in local Lighthouse 659 to 389 ms (median of five). Checked: every element box within 0.6 px before and after (only the 1px screen-reader-only headings move), scroll-through screenshots identical at 390, 768 and 1440 px once 2 px of antialiasing is allowed, same Tab order, no overflow 320 to 2560 on 12 routes. Gotchas: (1) `content-visibility` adds paint and layout containment, so anything that hangs outside a section (the Rx stamp hangs about 1.4rem below its card) must stay inside the section padding or it is clipped; (2) in a lab harness, a style injected by `addInitScript` ran before `documentElement` existed and silently did nothing, so inject by rewriting the stylesheet response; (3) font preloading gave only about 10 percent and was left out.
- 2026-12-31: lighter first load and a page-change effect. `src/shared/ui.tsx` and `logic.js` were copied over from ArogyaMedico-Premium (the QR library loads on demand, phones no longer probe WebGL, `istParts` is UTC+5:30 arithmetic instead of Intl; see the Premium Agent.md entry for the measurements). Then `src/business/later.ts` makes one lazy chunk of every page from `shared/pages.tsx`, and the shop dashboard (`Admin`, with its charts and `dash.css`) is its own chunk: main chunk 380 to 298 KB, `later` 22 KB, `Admin` 43 KB plus 11 KB of CSS, and a shared 2 KB `truck` icon chunk. **Rule: never import `../shared/pages` or `./Admin` statically in `App.tsx`.** The Shop login link warms the dashboard chunk on hover, focus and touch. Opening the dashboard goes through `PageFlow` too. `src/shared/pageflow.tsx` and `pageflow.css` are a new shared copy (Starter, Basic and Business; Premium and the chooser do not have it yet): `PageFlow k={route}` wraps the routes inside `main`, and every page after the first opens top-down while it rises a little (a `clip-path` wipe sized in screen heights plus a `transform`, 520 ms on a wide screen and 440 ms under 48rem; no opacity, so contrast checks never see half-faded text; nothing on the first page of a visit, with reduced motion or in print; the page has no clip or transform once it ends). It remounts per page, so the in-page `?cat=` and `?q=` changes do not replay it, and Back and Forward do. What tells it the visitor has moved is a `hashchange` handler added when the file loads, which runs before the app reacts. A page whose code is still loading shows `Wait` (`.pf-wait`, 60svh high) inside it, so the footer does not jump. `useWarm(load)` fetches the lazy pages after the first touch, scroll, key press or mouse move (250 ms later), so a test run that never touches the page never pays for them. Checks: tsc, 21 tests, build, every route and the dashboard at 390 and 1440 against the old build with motion reduced, no console errors, dashboard chunk not fetched before the link is touched, animation checked on a phone, a desktop and with reduced motion.

## Copyright header

Every source file starts with the copyright notice from LICENSE (`/*! ... */` in ts, tsx, js, mjs and css; an HTML comment in html). Put the same notice at the top of every new file and never remove it.
