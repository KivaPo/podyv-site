# Podyv Agency — Redesign Brief

Redesign the current `podyv.agency` landing page.

This is **not** a greenfield landing page invention.
It is a redesign of the existing page, using the current page structure and business content as the source material.

You may:
- rewrite copy to make it sharper
- merge or reorder sections
- improve narrative flow
- change layout and hierarchy substantially

You must not:
- ignore the current page and replace it with an unrelated concept
- insert internal product or business notes into public copy
- turn the page into a generic AI-generated agency landing page

---

## Internal Constraint

Average time on site is low, around 26 seconds.

This is an **internal UX and engagement constraint only**.
Do **not** mention this metric on the page.
Use it only to make decisions about:
- first-screen clarity
- pacing
- scroll hooks
- trust flow
- CTA timing

---

## Business Context

Podyv is a Ukrainian digital marketing agency focused on local online visibility for B2C businesses.

The agency's core positioning: helping local business owners get found by nearby customers — via Google Search, Maps, and Street View.

**Who the client typically is:**
- Owner or manager of a local business in Ukraine
- Has a physical location or service area
- Struggles with low online visibility: few reviews, weak Maps presence, no traffic from Google
- Not necessarily tech-savvy — needs confidence, not complexity
- Makes decisions based on trust and relevance, not feature lists

**Common niches Podyv works with:**
- медицина та стоматологія
- краса та догляд
- авто та СТО
- HoReCa (кафе, ресторани, готелі)
- локальні товарні бізнеси та послуги

Important:
- do not overfit the page to only those niches
- keep the offer relevant for any local B2C business

**What makes Podyv different (as understood from current page):**
- Specializes exclusively in local digital marketing, not general SMM or brand awareness
- Understands the Ukrainian local market specifically
- The team is small and hands-on, not a faceless large agency

---

## Main Goal

Primary CTA:
- encourage the visitor to write in Telegram

Secondary goal:
- build trust before contact

The page should warm visitors up, not aggressively hard-sell them.
The contact moment should feel like a natural continuation, not a sales push.

---

## Service Priority

Emphasize these services in this order:
1. Local SEO
2. Google Ads
3. Street View 3D
4. Google Business Profile

Present services not as a list of tools, but as a decision journey:
what problem does the client have → what does this service solve → why does it matter for a local business.

---

## Brand Constraints

**Color palette:**
- accent: `#185AB8`
- text: `#0F0F0F`
- background: `#FFFFFF`
- footer background: `#111111`

**Visual constants to preserve:**
- minimalist feel — white space over decoration
- pill-shaped buttons
- uppercase headings
- section labels with a blue dot (● Section Name)
- no gradients, especially no blue-purple AI gradients

**Typography:**
- headings: Archivo (preferred)
- body: Inter or Manrope (preferred)
- small deviation acceptable if clearly better
- load from Google Fonts

**Language:** Ukrainian only, throughout the entire page.

---

## Tone

Modern and confident.
Specific and concrete — avoid abstract agency-speak ("комплексний підхід", "якісний сервіс", etc.).
No corporate fluff.
Speak to the business owner directly, not to a marketing department.

---

## Current Page Structure

The existing page has these sections, in this order:

1. **Header / Nav** — logo, nav links, CTA button
2. **Hero** — headline, subheadline, primary CTA
3. **Services** — 4 service blocks (Local SEO, Google Ads, Street View 3D, Google Business Profile)
4. **Why Us / Differentiation** — reasons to choose Podyv
5. **Process** — how working with Podyv looks step by step
6. **Trust / Results** — metrics, results, or social proof
7. **Contact / CTA** — final call to action, Telegram link
8. **Footer** — links, contacts, legal

You may merge, reorder, or rename sections. You may not remove the core content categories (services, trust, process, contact).

---

## Current Page Problems To Solve

- hero message is too broad and generic — does not speak to the local business owner specifically
- too many repeated CTAs with low context — feels mechanical, not persuasive
- services are listed, but not shaped into a convincing decision journey
- differentiation is present, but too soft — sounds like every other agency
- process section is generic and expected — does not feel like a trust-builder
- trust is based on claims, not on a flow of relevance and clarity
- contact area is functional, but the page does not build enough momentum into it

---

## Redesign Objective

The redesigned page should:
- clarify what Podyv actually does in the first screen — specific, not general
- feel immediately relevant to local business owners
- hold attention longer through stronger section rhythm and narrative progression
- make Telegram contact feel like the natural next step, not a hard sell
- preserve the essence of the current business and services, but present them better

---

## Media & Imagery

No brand assets are provided.
You have full discretion to:
- use SVG illustrations or icons
- use CSS-based decorative elements
- use placeholder images or abstract shapes
- avoid photography entirely if the design works without it

Do not use stock photo URLs or external image services. All visuals must be either inline SVG, CSS, or base64.

---

## Technical Baseline

**Deliverable:**
- `index.html` — single self-contained file, or
- `index.html` + `styles.css` if separation is cleaner

**Viewport:**
- Desktop-only prototype — no responsive/mobile layout required
- Design for 1280px+ viewport width

**Navigation:**
- Sticky header with logo + nav anchors + CTA button
- Smooth scroll to anchors

**Performance (for a prototype):**
- Fonts loaded via Google Fonts with `display=swap`
- No JavaScript frameworks — vanilla JS only
- Minimal JS: only for scroll animations and mobile menu toggle
- CSS animations: subtle only, prefer `transform` and `opacity` over layout-affecting properties

**Accessibility (minimum):**
- All images have `alt` text
- Sufficient color contrast (WCAG AA: 4.5:1 for normal text)
- Semantic HTML: `<header>`, `<main>`, `<section>`, `<footer>`, proper heading hierarchy
- CTA buttons are `<a>` or `<button>` elements, not `<div>`

**Telegram CTA:**
- Use `https://t.me/podyv` as the placeholder link
- All Telegram CTAs should open in a new tab: `target="_blank" rel="noopener"`

**Browser support:**
- Modern browsers only (Chrome, Safari, Firefox — last 2 versions)
- No IE11 support needed

**Animations:**
- Subtle scroll-reveal is acceptable
- Do not overload with animation — less is more
- No looping animations on first screen that compete with reading

---

## What Not To Do

- do not mention internal metrics like time on site
- do not expose internal financial metrics
- do not emphasize internal team or agent structure
- do not make case studies the primary first-screen element
- do not use blue-purple AI gradients
- do not overload the page with animation
- do not make the phone number the main CTA
- do not use `<div>` soup — structure semantically
- do not use external image URLs (Unsplash, Pexels, etc.)
