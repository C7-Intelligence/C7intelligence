# CLAUDE.md — C7 Intelligence Website

## Project Overview

Corporate presence website for **C7 Intelligence**, the AI integration & custom software development business unit. C7 Intelligence is a DBA of **Cyber7 Group LLC** (cyber7group.com), the umbrella company for three DBAs:

| DBA | Focus | Domain |
|---|---|---|
| C7 MSP | Managed IT / cybersecurity for SMBs | c7msp.com |
| C7 Infrastructure | Data center / systems integration | c7infrastructure.io |
| C7 Intelligence | AI integration / custom software dev | c7intelligence.io (this repo) |

The three DBA sites are intentionally **visually distinct**. This site must NOT drift toward the MSP look (dark ops-center, amber/teal, Space Grotesk) or the Infrastructure look (deep-blue enterprise, Sora/JetBrains Mono, blueprint). It stays distinct through its light, editorial layout and serif headings; the red accent is shared with the parent logo on purpose.

**Positioning:** pragmatic, anti-hype AI. "AI that actually ships." Small pilots, fast proof, production-grade. Honest about what AI can't do.

## Tech Stack & Hosting

- Pure static HTML/CSS, no build step. Every page links the shared stylesheet `/assets/site.css`; pages live in folders (`/faq/index.html`) for clean URLs. JS is limited to inline onclick handlers that close the mobile menu. All text must stay in the static HTML (AI crawlers often skip JavaScript).
- Hosted on GitHub Pages — deploy from `main` branch, root folder.
- Custom domain: c7intelligence.io (GoDaddy DNS → GitHub Pages A records + www CNAME).
- Public repo — no secrets, keys, client names, or internal info, ever.

## Repo Structure

```
index.html                      # homepage (overview of services; acts as the AI "hub")
who-we-help/index.html          # examples by type of business; links to industry pages
accounting-firms/index.html     # AI consulting & automation for accounting/CPA firms
security/index.html             # how client data is protected; AI readiness
faq/index.html                  # grouped FAQ (visible headings, FAQPage schema)
harmony/index.html              # video demos of Harmony, the EHR and patient app built for a client
ai-integration.html, knowledge-assistants.html, workflow-automation.html
                                # Jason's 2026-10-08 answer pages (own dark styling); Phase 2 replaces them
robots.txt, sitemap.xml, llms.txt
CLAUDE.md                       # this file
assets/
  site.css                      # ALL styling for every page
  c7-shield.png                 # Cyber7 shield mark (nav)
  c7group-logo-dark.png         # full parent logo, 800px original
  c7group-logo-sm.png           # 168px copy used in the footer
  favicon.png                   # 64px shield favicon
  harmony-staff.mp4, harmony-patient.mp4            # demo videos (720p, 15fps, AI voiceover, about 1.1 and 1.4MB)
  harmony-staff-poster.jpg, harmony-patient-poster.jpg  # their poster frames
```

## Design System (distinct from siblings)

- **Fonts:** Red Hat Display (headings, buttons, labels) + Red Hat Text (body), chosen by the owner on 2026-12-03 from three mockups. Earlier stacks were dropped for looking AI-generated: Fraunces/Manrope/Fira Code (2026-11-05), then wide Archivo + IBM Plex Sans (2026-12-03). No stretched/expanded headings.
- **Palette (CSS variables in `:root`), taken from the Cyber7 shield logo:** `--accent` #bf3f2f brick red (logo red is #c04030; hover `--accent-ink` #962f23), silver-grey neutrals (`--bg` #fafaf9, `--bg-2` #f1f1ef, `--line` #e1e1de, `--muted` #73737a), near-black `--ink` #1c1c1e, charcoal `--dark` #1e1e21 for the assistant card and contact panel. **No purple/violet anywhere** — the owner replaced it on 2026-11-05 because it looked AI-generated and did not match the logo.
- **Feel (2026-11 redesign):** plain, sharp, corporate. White background, one accent (the logo red), thin rules instead of boxed cards, 3–4px corners, a 3px red bar on the header, the parent Cyber7 Group logo in the footer. Headings in sentence case (no "Title Case: With Colons" H1s); no decorative rule above each heading; the logo text is not all caps. No gradients, no serif display type, no icon tiles, no check-mark rows, no "// labels", no pill buttons. Owner asked for the site not to look AI-generated; keep it that way.

## Page Sections (in order)

1. Header/nav (sticky, blurred), the same on every page — shield + "C7 Intelligence", links (What we do / Who we help / Security / FAQ), "Get a free review" button; below 900px a `<details>` hamburger menu. Keep it to 6 items or fewer.
2. Hero — "Your team's busywork, handled." + two-sentence lead + primary/secondary buttons + three check-mark facts (free review, demo in ~2 weeks, nationwide). Right: dark "C7 assistant · example" card styled as a chat (question bubble, four result rows that fade in, before/after panel: 2 days of data entry → done by 7am). CSS-only animation; reduced-motion shows the final state.
3. What we can do for you (`#offers`) — 8 cards in a 4-column grid: AP, AR, QuickBooks & system integrations, dashboards & reporting, company handbook assistant, Microsoft 365 assistant, quotes/proposals/emails, CRM build-outs. Footer line points custom-software requests to #contact.
3a. See something we built (`#work`) — the Harmony staff demo video beside a short description, linking to `/harmony/`. Added 2026-12-22.
4. How it works (`#how`) — 3 numbered steps: free review (30 min) → working demo (~2 weeks) → build and support (scope-dependent)
5. Why work with us (`#why`) — 3 columns: security built in (Cyber7 Group), works with what you have, straight answers
6. FAQ (`#faq`) — 5 `<details>` questions, first open by default
7. Contact (`#contact`) — dark panel: email button (subject pre-filled "Free workflow review"), phone, Louisville office address
8. Footer, the same on every page — brand, the identity sentence ("C7 Intelligence is the AI practice of Cyber7 Group, a managed IT, cybersecurity and AI company serving businesses of every size and industry nationwide."), small Cyber7 Group logo, site links, contact + address. No LinkedIn, no sibling cross-links.

Inner pages (`/accounting-firms/`, `/security/`, `/faq/`) follow the brief's template: crumbs, H1 naming service + audience, one-sentence answer that names "C7 Intelligence, the AI practice of Cyber7 Group", primary button "Book a free 30-minute workflow review" (top and bottom), then sections reusing the homepage components (ruled `.offers` list, `.steps.five`, `.prose`, `.plain-list`, FAQ accordion), contact panel, footer.

## AI-visibility plan (owner's brief)

Source: the owner's Claude Doc "Cyber7 Group Website Brief: AI Visibility". Decisions made 2026-12-03:
- Build on **c7intelligence.io**, not cyber7group.com/ai/. Pages are written so they can move there later (the owner has not confirmed the move; it would also need Cloudflare redirect rules, since GitHub Pages can't send 301s).
- **No pricing page and no prices**, overriding the brief. Copy says "fixed quote after the free review."
- Phase 1 shipped: homepage updates, `/who-we-help/`, `/accounting-firms/`, `/security/`, `/faq/`, robots/sitemap/llms.txt, JSON-LD on every page.
- Phase 2 (not built): automation, assistants, managed AI, consulting/readiness, manufacturing, how we work, service area pages; then replace Jason's three answer pages with redirects to their matching new pages.
- Waiting on the owner: founding year, states where clients are, team/About details, case studies or quotes with permission, LinkedIn/Google Business/Clutch/G2 links for `sameAs`. Never invent any of these.

Titles: `[Service] for [Audience] | C7 Intelligence`, under 60 characters. Meta descriptions under 155. One H1 per page. FAQPage JSON-LD must match the visible questions exactly (the Phase 1 build generated both from the same data).

SEO: every page has a meta description, canonical, Open Graph/Twitter tags, and an `@graph` JSON-LD block with the shared ProfessionalService (`@id` https://c7intelligence.io/#org, Louisville address, areaServed United States) plus Service and/or FAQPage where relevant. Add new pages to `sitemap.xml` and `llms.txt`.

## Key Content Facts

- **Phone:** 502-473-5020
- **Service area:** Nationwide, mostly remote. Owner (2026-12-03): keep the focus nationwide and don't emphasize location. The Louisville address appears ONLY in the footer and the JSON-LD `address`; never in headlines, body copy, FAQs or the identity sentence. Never name Charlotte or any other client city.
- **Audience:** every size and industry. Owner (2026-12-03): don't let one industry dominate. "Who we help" is in the nav; industry pages (e.g. `/accounting-firms/`) are linked from it and the footer, never the main nav.
- **Customers:** not niche — any size, any industry
- **Primary CTA:** free 30-minute workflow review (owner-approved offer) — used in nav, hero, examples card, process step 1, FAQ, and contact panel
- **Timeline claim:** working demo in ~2 weeks for most projects; full build depends on scope. No pricing on site (quoted per project)
- **Email:** info@c7intelligence.io (mailbox confirmed working by owner, 2026-09-24)
- Service credibility draws on real experience: Azure AI Foundry, Azure AI Search, SharePoint indexing, embeddings/RAG builds, RPA (Playwright), infrastructure background
- Tone rules: anti-hype, concrete, honest ("we'll tell you honestly why it won't work"). Avoid buzzword salads and inflated AI claims.

## Known Issues / TODO

- No case studies yet — a case-study section can be added once shippable references exist (mirror the Infrastructure site's pattern if desired, restyled to this design).
- Harmony demo videos (added 2026-12-22): `/harmony/` and the homepage `#work` section show two captioned demos, with a voiceover reading the captions, of the EHR and patient app. Rules (owner, 2026-12-22): say it was built for a client without naming the client in the copy (the J Harmony brand is visible in the videos), and say we can build the same system for other practices; do not say it is not for sale. The videos show a fictional patient and made-up data and each one carries a line saying so; no claim that it is in use with real patients. Videos use `preload="none"` with a poster so they add nothing to page weight until played; with the voiceover they run a little over the 1MB-per-asset guideline, which the owner's request for audio outweighs. The source recordings (1080p) live outside this repo.
- Consider a DBA-specific shield color variant if per-brand marks are created.

## Conventions for Edits

- Put all styling in `assets/site.css`; never inline a page-specific `<style>` block. Reuse existing components before adding new ones.
- Keep the logo-red / silver / charcoal palette and the Red Hat Display + Red Hat Text type stack (see Design System).
- Keep total page weight low; compress any added media (<1MB per asset).
- Footer must keep the Cyber7 Group identity sentence and logo. Do not add LinkedIn or sibling-site links unless the owner asks.
- Keep copy anti-hype: no "revolutionary," no "cutting-edge," no unverifiable claims.
