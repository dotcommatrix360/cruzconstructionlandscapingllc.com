# Client site notes

Use the `local-business-website-builder` skill for all work in this repo. Agency standard: **Astro, static output.**

## Business (fill in; facts live in `site.config.json`, client-confirmed only)
- Name / industry / service area: Cruz Construction & Landscaping LLC · kitchen, bathroom, basement remodeling and finish trades · Holland, MI & West Michigan (area carried over from the client's Canva site; confirm)
- Primary conversion: call 616-344-5421 (GoHighLevel number, owner-confirmed business line 2026-11-19; replaced 616-502-1874) or the estimate form (GoHighLevel "Website Form" 8W8Q7JOUkFQHxrIhMbgy, embedded inline, since 2026-11-19).
- Brand source: client logo (white/grey on black) + the approved dark concept (concept 1) · Fonts: Barlow Condensed + IBM Plex Sans (self-hosted via @fontsource)

## How this site is built
- Astro (`output: 'static'`) → plain HTML/CSS/JS in `dist/`. No server, no adapter, no React/Vue unless a feature genuinely needs it (record why below).
- Pages: `src/pages/`. Shared UI: `src/components/`. Page templates: `src/layouts/`. Tokens: `src/styles/tokens.css` (the only place colors/type/spacing are defined).
- Repeated content = content collections in `src/content/` (blog, services, locations, testimonials), schemas in `src/content.config.ts`. One route renders each collection; `permalink:` keeps an old URL exactly.
- Business facts, nav, CTA, integrations, redirects, hosting: `site.config.json` (single source of truth).
- Images: originals in `src/assets/images/`, rendered with `<ResponsiveImage>` (AVIF/WebP, width/height, lazy; `priority` only for the hero). Real client photos only — never present AI-generated or stock images as the client's work.
- `integrations/hosting-files.mjs` writes `sitemap.xml`, `robots.txt`, `_redirects` and the `.htaccess` redirects into `dist/` on every build.
- Never commit `dist/`, `node_modules/`, `.astro/`, `.env*` or credentials. Always commit `package-lock.json` (CI and the deploy workflow use `npm ci`; staging and production must install identical versions).

## Workflow (one repo, one branch: `main`)
1. Edit sources → `npm run build` → `npm run validate` → `npm run check:protection` (zero errors) → `npm run check:browser`.
2. Commit directly to `main` and push. No other branches.
3. **Staging (automatic):** Cloudflare Pages builds `main` (framework Astro, `npm run build`, output `dist`, Node from `.node-version`). https://cruzconstructionlandscapingllc.pages.dev (project `cruzconstructionlandscapingllc`, `NODE_VERSION=22.22.0`, preview deployments off) — noindexed by `public/_headers`.
   Claude may manage this staging project with `cloudflare-pages.mjs` (detect/create/configure/status/logs/retry/verify).
4. Claude reports "Ready for production approval" with test evidence.
5. **Production (manual, owner-approved):** Actions → "Deploy production" → Run workflow (type the domain). Uploads only `dist/`. Target: cloudflare-pages (pushes to `main` deploy live; the Hostinger workflow is not used).
   Claude never runs it, and never changes DNS, domains, hosting panels or production settings, without the owner's explicit approval in the conversation.

## Hosting
- Production host: Cloudflare Pages, same project as staging (`cruzconstructionlandscapingllc`) → https://cruzconstructionrestoration.com since 2026-12-22 (bare primary; www, cruzconstructionlandscapingllc.com and its www 301 → new bare domain via Cloudflare redirect rules; old zone kept for email cruz@cruzconstructionlandscapingllc.com). Before 2026-12-22 the primary was cruzconstructionlandscapingllc.com. Owner approved go-live and DNS change 2026-11-02. **Every push to `main` now deploys live.** Previous DNS: apex A 54.149.79.189 and 34.216.117.25 (old site), no www.
- Staging: Cloudflare Pages project `cruzconstructionlandscapingllc` → https://cruzconstructionlandscapingllc.pages.dev (GitHub `main`, `npm run build` → `dist`)
- GitHub environment `production` with required reviewer: TODO (yes/no)

## Integrations
- GTM / GA4 / Clarity / forms / booking: TODO (IDs in `site.config.json` → `integrations`; tracking loads on the production hostname only)

## Deviations from the standard
- `@fontsource/barlow-condensed` and `@fontsource/ibm-plex-sans` added (self-hosted fonts, no Google Fonts request).
- Starter blog and permalink routes removed: no blog yet, no WordPress URLs to keep.
- **SMS compliance (A2P 10DLC):** 2026-11-06 the estimate form was replaced by a chat panel for the A2P review; A2P approved; on 2026-11-19 the estimate form came back on home, contact and every service/area page, and the same day the mailto form was swapped for the inline GHL "Website Form" (`EstimateForm.astro` → `GhlForm.astro`, form_embed.js; keep the iframe id `inline-<formId>`, one per page). SMS opt-in now lives in two places: the LeadConnector chat widget's consent box ("Cruz Chat Widget" 6aff8fd79df20d5d1fbcfb0d since 2026-11-19: SMS/Email widget type with one optional consent checkbox, project texts only since 2026-12-25, black/gold, Cruz mark avatar; replaced the locked A2P widget; `ChatWidget.astro`, every page except /feedback/ and /marketing-form/) and the GHL Website Form's own two A2P consent checkboxes: project texts, and specials separately (Twilio error 30913: never combine them; managed in GHL; add no extra consent text on the site). `#estimate` links go to the form; only `[data-open-chat]` opens the chat. Privacy policy lists the estimate form (texts only with its consent box) and keeps the carrier SMS language (no sharing of mobile opt-in data, STOP/HELP, frequency, rates).
- Facts source: the client's Fillout CSV only. The concept presentation (dotcommatrix360.com/cruz/) is for layout/sections; its phone, services and owner name are placeholders.
- Headings: on every page the H1 is the small keyword line ("Kitchen Remodeling in Holland, MI"); the big display title is a conversion headline (`headline:` in service front matter). Owner's rule.
- No /services/ overview page (owner's choice): header Services dropdown lists each service page; /services/ 301 → /. Every service and area page has the estimate panel (opens the chat) in the hero (`FormHero.astro`). Sticky Call / Free estimate bar on all screen sizes.
- Service-area pages: Holland + 10 towns (Grand Rapids, Zeeland, Hudsonville, Jenison, Grandville, Wyoming, Grand Haven, Spring Lake, Saugatuck, Allendale), 2026-11-20. Owner confirmed on the 2026-11-03 call: "anywhere in West Michigan, ~50-minute radius from Holland". Each town has its own localDetails, a "Typical <town> projects" paragraph and a town FAQ (keeps validate.mjs duplicate check at 0 errors). LocationLayout: trust strip, intro + local card, real project photos, reviews, compact service cards, how it works, FAQs, nearby towns.
- Google Business Profile (2026-11-20): primary Remodeller + 9 categories, phone 616-344-5421 (cell as second), website, 20 service-area towns, 18 services. Photos: only real job frames + square logo (no stock).

## Project videos & real photos (2026-11-11)
- Source: the client's Google Drive folder "Cruz Construction" (7 vertical phone videos, 720×1280). Re-encoded for the web (H.264, faststart, ~1 Mbps) into `public/videos/`; data in `src/lib/videos.ts` (title, description, poster frame, which service pages show it); rendered by `ProjectVideos.astro` (click to play, `preload="none"`, no autoplay, VideoObject JSON-LD; swipeable row on phones).
- Shown on the home page ("Project videos") and on each matching service page. Kitchen, backsplash and cabinet pages have no video yet.
- Two clips (`two-story-home-flooring-paint-trim`, `bedroom-remodel-framing-to-finish`) had xHE-AAC audio that Firefox/most Chrome builds cannot play, so they are published without sound. The other five keep their original audio: it was not reviewed by ear, so confirm with the client it contains no licensed music before it is a problem.
- All non-kitchen photos are frames from these videos (sharpest frame near each chosen moment); the home "See the difference" section uses real before/after pairs of the same room. Never pair different rooms. Frames with the burned-in "Before…/After" text were not used.
- Large files: keep each video well under Cloudflare Pages' 25 MiB per-file limit.

## Reviews
- Two Facebook recommendations (Denise L., Madeline L.) in `src/content/testimonials/testimonials.json`, provided by the owner 2026-11-02; shown as section 2 on home and after the hero on every service page. Facebook shows recommendations, not stars: never claim a star rating. A third (Tony N.) was left out because it says he had not seen the work yet. "Satisfaction guaranteed": owner confirmed on the 2026-11-03 onboarding call ("the client has to be satisfied when the work is completed"); no written terms, so never add conditions or refund promises.

## Business cards
- Print files in /home/user/cruz-business-cards (outside the repo). Their reviews QR points straight at https://cruzconstructionlandscapingllc.com/feedback/ ("How did we do?" feedback page, noindex; 4-5 stars go to the review site, 1-3 stars to a private form with no public review link, owner's choice 2026-11-02, a Google review-gating risk). Its buttons come from `site.config.json` → business.reviewLinks: Google review link set 2026-11-19, so 4-5 stars go to Google immediately (no interstitial screen, owner's choice 2026-11-19). /review and /reviews 301 to /feedback/ (site.config.json redirects). Rating is a vertical list of full-width rows, 5 stars (Excellent) first, so phone taps can't miss (2026-11-19). The 1-3 star private form is the inline GHL form "Review Feedback" `wG85iAiNw4md1OMBOTa9` (since 2026-11-19, replaced the mailto form; first name, phone, email, "What went wrong?"; GHL shows its own thank-you); a submission triggers the GHL "Negative Feedback Received" workflow alert to Miguel.
- The "10% off your remodel" QR points at /offer (302 → /get-your-discount/ since 2026-11-19). The 10% offer comes from the agency presentation: the client must confirm it before printing. No review incentives (Google/Facebook/FTC rules).

## GHL pages (2026-11-19, all noindex, out of the sitemap, not in the nav)
- /owner/: owner guide for Miguel (app, inbox, pipeline, review requests, 4 video slots in `src/pages/owner.astro`; videos go in public/videos/owner/<slug>.mp4 then set ready: true). Not in robots.txt on purpose (public file). Password-protected since 2026-11-21 by functions/owner/_middleware.js (password given to the owner by Visar; cookie lasts 1 year).
- /get-your-discount/: past-customer discount, GHL "Discount Form" pMf6jdupF57gjqrXKOJQ (discount amount lives in the form, never on the page).
- /marketing-form/: internal, for Miguel to add a finished customer (GHL form XlcBPFO1AcZMCQbV5int → review request + 1-year follow-up). `minimal` layout, no chat.

## License (verified on LARA Accela 2026-11-19)
- Company: Residential Builder Company #262500681, Cruz Construction & Landscaping LLC, Holland 49424, expires 05/31/2028 (shown on site). Individual: Miguel Angel Cruz, Residential Builder Individual #242501082, issued 07/22/2025, expires 05/31/2028.

## From the onboarding call (tl;dv, 2026-11-03)
- Service area: West Michigan, ~50-minute radius from Holland (Holland, Grand Rapids). Hours: 7am to 5pm, weekends every other week if needed, takes weekend calls (site shows Mon–Fri 7–5). Owner photo: not for now. Past-customer offer: 10% off, no conditions, applied at the estimate. Review incentive: $1 meal donation per review. Before 2025 he worked industrial (not used on site).

## Open TODOs from client
- Business address (as registered for A2P/EIN) kept in site.config.json but hidden on the site since 2026-11-23 (owner does not want it shown; hideAddress: true). Real kitchen / backsplash / cabinet photos (those three service pages and the kitchen tab still use stock, unlabelled per the owner 2026-11-02; sources in `src/assets/images/CREDITS.md`) · original phone files (1080p/4K) of the project videos for sharper stills · GA4/GTM IDs · production domain/host

## Owner guide + automations (2026-11-19)
- /owner/ page: help line (text Visar 888-277-3619), numbers line (business 616-344-5421 → cell 616-502-1874), Thursday check-in note, scam warning on top, temporary "connect Facebook & Instagram" card (remove after Miguel connects), 12 task videos, How it works. Video sources in tools/owner-videos/.
- GHL: owner alerts rewritten (short, name+phone, "Dotcom Matrix 360 auto alert"); new workflows "Incoming Text -> Notify Miguel", "Any New Lead -> Jobs Pipeline (New Lead)", "DND On -> Jobs Pipeline (Spam)"; Spam stage added; forms show on-form thank-you messages (no /thank-you page); sender info "{{senderID}}:" at start; Miguel's user phone = 616-502-1874; Miguel has Integrations (native) permission. FB/IG alert workflows unchanged until pages are connected.
