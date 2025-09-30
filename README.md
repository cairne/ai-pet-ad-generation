# petAdGen AI

petAdGen AI is an AI-powered creative studio built with the Next.js App Router. It transforms a single product photo into social-first keyframes and motion clips for TikTok, Reels, and YouTube Shorts. Explore the live marketing site at [https://www.petadgen.com/](https://www.petadgen.com/).

> **Note**: this repository implements the front-end experience only. All generation flows are backed by an in-memory mock API; no real rendering services or persistent backend are connected.

## Highlights
- **AI Studio workflow** – upload a product image, pick a template, adjust aspect ratio/prompt, then launch a generation job with live polling.
- **Template-driven storytelling** – six vertical video scenes tailored for pet brands with realistic lighting, props, and motion.
- **Result sharing & downloads** – export HD imagery, grab MP4 clips, copy share links, or generate QR codes directly from the result page.
- **Responsive hero showcase** – mobile users see poster thumbnails with tap-to-play controls; desktop users enjoy autoplay previews.
- **Dynamic SEO & analytics** – Google Analytics `gtag.js`, structured data, robots.txt, sitemap.xml, and rich metadata are generated on the fly.
- **Mock backend for demos** – a lightweight in-memory job simulator powers the experience until a production render service is connected.

## Tech Stack
- **Framework**: Next.js 15 (App Router, React Server Components by default)
- **Language & Styling**: TypeScript, Tailwind CSS, Shadcn UI, Radix UI, class-variance-authority
- **State & Utilities**: React 19, `nuqs` for URL search params, `sonner` for toasts, `lucide-react` icons, `embla-carousel`
- **Tooling**: ESLint 9, TypeScript 5, Tailwind v4, cross-env for script portability

## App Architecture
- `app/`
  - `layout.tsx`: global fonts, GA script, schema.org JSON-LD, header/footer, toast provider, analytics stub
  - `page.tsx`: homepage composition (hero, showcase, template gallery, features, FAQ)
  - `studio/`: AI studio entrypoint rendering `StudioInterface`
  - `pricing/`, `auth/`, `contact/`, `privacy/`, `terms/`: marketing and legal surfaces
  - `result/[id]/page.tsx`: result viewer with metadata generation, polling, and share tooling
  - `api/jobs`: mock REST endpoints for creating and reading generation jobs
  - `robots.txt` & `sitemap.xml`: runtime SEO resources with environment-aware origins
- `components/`
  - `home/`: hero videos (with mobile play button), showcase carousel, template cards, feature grid, FAQ
  - `studio/`: upload box, template grid, aspect ratio selector, prompt input, progress overlay, generate CTA
  - `result/`: viewer shell, share panel, video generation upsell, progress overlay
  - `pricing/`: hero, plan matrix, FAQ
  - `layout/`: header and footer UI
  - `ui/`: Shadcn/Radix primitives (button, card, dialog, tabs, etc.)
  - `analytics.tsx`, `toast-provider.tsx`: global client helpers
- `lib/`
  - `api.ts`: typed fetch helpers for the mock job endpoints
  - `mock-db.ts`: in-memory job state machine (PENDING → IMAGE_DONE → VIDEO_DONE)
  - `seo.ts`, `template-meta.ts`, `tracking.ts`, `utils.ts`: shared business utilities
- `types/`: shared TypeScript interfaces for payloads, job status, templates, etc.
- `public/`: hero video previews, poster images, template assets, logo, showcase samples

## Key User Flows
1. **Homepage discovery** – visitors browse hero videos, before/after showcase, template catalog, feature breakdown, and pricing tiers.
2. **Studio generation** – users upload or sample product imagery, select a template, tweak prompts, and launch the mock job pipeline with progress feedback.
3. **Result engagement** – once jobs reach `VIDEO_DONE`, users download assets or share via social integrations, QR codes, and deep links.
4. **Pricing & conversion** – tiered plans explain credit usage, rollover rules, and upgrade paths with contextual CTAs.

## SEO & Analytics
- Google Analytics `gtag.js` injected via `next/script` with configurable tracking ID.
- `app/layout.tsx` publishes extensive OpenGraph, Twitter, and robots directives.
- `sitemap.xml` is generated per request with dynamic template routes and monthly changefreq/priority.
- `robots.txt` respects the deployment origin and surfaces the sitemap URL.
- Schema markup: homepage hero renders a `VideoObject` JSON-LD block, and the layout defines a `WebSite` schema for search actions.

## Getting Started
```bash
npm install
npm run dev           # start Next.js on http://localhost:3000

npm run lint          # run ESLint (project uses flat config)
npm run build         # create the production build
npm run start         # serve the production build
```

### Environment Variables
Create a `.env.local` if you need to override defaults:

```
NEXT_PUBLIC_GA_ID=G-B13CSWPWWN
```

The mock job simulator does not require additional secrets. Integrations such as real analytics, storage, or render services can be added behind new env keys.

## Mock API & Job Lifecycle
- `POST /api/jobs`: creates a mock job ID and stores it in the in-memory map
- `GET /api/jobs/:job_id`: returns evolving job status (`PENDING` → `IMAGE_RENDERING` → `IMAGE_DONE` → `VIDEO_RENDERING` → `VIDEO_DONE`)
- The front-end polls every 2 seconds until reaching a terminal state and redirects to `/result/{job_id}` when assets are ready.

## Development Tips
- Update hero video resources (MP4 + PNG poster) under `public/hero/` for new creative.
- Extend `TEMPLATE_SLUGS` and `TEMPLATE_INFOS` to add scenes; sitemap and studio UI will adapt automatically.
- Replace `mock-db.ts` with real API integrations when production-ready.
- Connect `lib/tracking.ts` and `components/analytics.tsx` to your preferred telemetry provider before launch.

## Deployment Checklist
- `npm run lint && npm run build`
- Configure `NEXT_PUBLIC_GA_ID` and any additional env secrets in the hosting provider.
- Ensure `app/robots.txt` and `app/sitemap.xml` are accessible post-deploy.
- Verify hero autoplay vs. mobile tap-to-play interactions on target devices.
- Swap placeholder assets (`/hero/*.mp4`, `/public/logo.png`, etc.) with brand-approved media.

## License & Attribution
No explicit license is bundled. Add a LICENSE file before open-sourcing and update footer copy if corporate ownership changes.
