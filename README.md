# Adam Harris — Homepage Concept Mockup

Concept homepage for Adam Harris, RIBA Chartered / ARB-registered residential
architect in Bristol, built as a free homepage mockup for client review.

> **Concept mockup disclaimer:** This is a design concept, not Adam Harris's
> live website. Imagery is placeholder concept imagery, not his built work,
> and is labelled as such in the page. The consultation form is a demo and
> does not submit anywhere. The page carries `noindex, nofollow` (meta tag
> plus an `X-Robots-Tag` header in `vercel.json`) so preview deployments
> cannot compete with the real site in search results.

## Stack

- Single self-contained `index.html` (~880 KB): HTML5 + modern CSS +
  vanilla JavaScript. No build step, no framework.
- All 15 concept images are optimised WebP (resized to display size,
  quality ~72, metadata stripped) embedded as base64 data URIs, so the one
  file renders identically in a preview panel, as an email attachment, and
  on any static host. Original descriptive filenames are kept in
  `data-image-file` attributes; alt text is descriptive and honest.
- Only external dependency: Google Fonts (Inter, weights 300–700,
  `display=swap`, preconnect) with system-font fallback.
- Responsive: desktop, tablet and mobile layouts with breakpoints at
  1100px (menu), 860px and 640px; verified at 1440 / 1024 / 768 / 390px
  with no horizontal scrolling. Hero image uses `fetchpriority="high"`;
  below-fold images are lazy-loaded with width/height set to prevent layout
  shift. Scroll-reveal respects `prefers-reduced-motion` and content is
  visible without JavaScript.

## Design reference

Architect X Figma template, Home V2 frame. Section order: Header → Hero →
Stats → Services → Process → Projects → Design/About → Testimonials → FAQ →
Consultation CTA → Journal → Footer. Rebranded to Adam's identity: yellow
`#FFCB00` AH monogram and CTAs with near-black text, ink `#1A1919`, white,
pale grey `#F6F6F6`, pale stone `#E8E0D2`. Stats show credentials only
(20 years, RIBA, ARB, Bristol) — no invented counts, phone number or fees.

## SEO / AEO / GEO

- **SEO:** single Bristol-intent H1, semantic landmarks and heading
  hierarchy, title/meta description, canonical to `https://adamharris.archi/`,
  Open Graph/Twitter tags, internal anchor links, JSON-LD graph (WebSite,
  WebPage, Person, ProfessionalService/LocalBusiness with verified fields
  only, Service offers, FAQPage matching the visible FAQ, BreadcrumbList).
  No fake ratings or review schema.
- **AEO:** five question-led FAQs with short direct answers, mirrored in
  FAQPage schema.
- **GEO:** explicit entity copy (name, RIBA/ARB credentials, Bristol base,
  South West & Wales, specialisms), consistent name/address/email, links to
  the ARB register entry and RIBA, original project facts, about block.

## Deploying the preview (Vercel)

This folder is a static site: import the repository into Vercel with no
framework preset and no build command; `index.html` is served at `/`.
`vercel.json` adds `X-Robots-Tag: noindex, nofollow` and basic security
headers to every response. Remove those headers only for a production
launch on the real domain.

## Production migration (WordPress + Elementor)

1. Rebuild sections 1:1 in Elementor with a lightweight theme; set global
   colours/fonts to the palette above and Inter.
2. Custom post types for Projects (location, year, budget, gallery) and
   Testimonials; Journal becomes standard Posts. Replace **all** concept
   imagery with real project photography before launch.
3. Wire the consultation form to a form plugin with spam protection and
   email notifications; add a thank-you state.
4. Remove the `noindex` meta/header. Set permalinks, XML sitemap and
   robots.txt via an SEO plugin; carry over title/meta, canonical and
   JSON-LD without duplicating FAQ schema.
5. 301-redirect old URLs: `/consultation`, `/testimonials`, `/journal`
   (keep old article URLs alive if recoverable).
6. Add `llms.txt` summarising the practice for AI answer engines (emerging
   convention), and decide AI-crawler access in robots.txt with the client.
7. Align Google Business Profile NAP with the site, submit the sitemap in
   Search Console, verify Core Web Vitals on mobile.
8. Confirm before launch: current address, phone number, consultation
   format/fees if published, and project photography rights.
