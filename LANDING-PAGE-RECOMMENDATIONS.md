# Impact Marketplace — Landing Page Redesign Recommendations

A working, high-fidelity mockup of every recommendation below is in
**`impact-marketplace-landing.html`** — a single self-contained file you can open in any
browser. It uses the same brand system as the Structure Studio (navy `#1F2334`, coral red
`#EE4E54`, slate `#505D75`, Greycliff CF with Arial fallback).

## Positioning shift baked into the copy

The previous design plan framed Impact Marketplace as a marketplace platform. The mockup
reframes it as a **full-service NMTC advisory**: the hero, process section, and CTAs all
communicate "we engage with your project, put the deal together, source and secure
allocation, and close it." The word "marketplace" stays in the brand; the copy makes clear
you do the work, not just the matching.

## Recommended page architecture (top to bottom)

1. **Hero (dark navy)** — Eyebrow "New Markets Tax Credit Advisory," headline
   *"We take community projects from first conversation to closed NMTC deal,"* two CTAs
   (Start Your Project / Try the Free Structure Studio), and an animated four-stat counter
   band: Allocation Secured, Deals Closed, Jobs Created, Communities Served.
   ⚠️ **The stat values are placeholders** — edit the `data-target` attributes in the
   hero before launch.
2. **Trust bar** — CDE/investor wordmarks (Regions, Truist, Pathway, Heartland, Cadence).
   Replace text wordmarks with real logos once you have permission to use them.
3. **How It Works (light)** — Four numbered steps matching your actual service:
   Engage → Put the Deal Together → Source & Secure Allocation → Close. This section is
   the single most important addition; it's what separates you from a listing platform.
4. **Who We Serve (dark)** — Three audience cards (Project Sponsors, CDEs, Investors),
   each with its own value proposition, checklist, and CTA.
5. **Testimonials (light)** — see below.
6. **Structure Studio teaser (dark)** — Promotes the free tool as a lead magnet with a
   stylized mini-diagram and a launch button. Free interactive tools are a genuinely
   cutting-edge differentiator in this space — keep it on the homepage.
7. **Final CTA** — "Your project might already qualify" + free 20-minute assessment.
   Low-commitment asks convert far better than "Contact us."
8. **Footer.**

## Testimonials: recommended style and why

**Recommendation: a spotlight carousel with audience tabs, not a rolling ticker.**

- Your quotes are long-form and substantive (McNeilus and Regions run 80+ words). Rolling
  marquees and multi-card sliders only work for one-line quotes; they'd force brutal
  truncation of your best material.
- The spotlight shows **one quote at a time, full and unabridged**, auto-advancing every
  9 seconds with a cross-fade. It pauses on hover, has prev/next arrows, progress dots,
  and an explicit Pause button (also respects `prefers-reduced-motion`).
- **Two tabs — "Project Sponsors" and "CDEs & Investors"** — let each visitor self-select
  into proof from their peers. A CFO reads Aaron Tarasenko; a CDE reads Hank Helton. This
  mirrors the three-audience structure of the rest of the page.
- All nine testimonials you provided are wired in verbatim.

If you later want motion higher on the page, a slow horizontal **logo marquee** in the
trust bar is the right place for "rolling" — logos tolerate movement; paragraphs don't.

Two upgrades worth doing when assets exist:
- Replace the initials avatars with real headshots (Jackie Joyner-Kersee especially —
  that's a nationally recognizable face).
- Add a project photo or rendering beside each quote (McNeilus facility, JJK FAN Center).
  Real steel and real buildings beat any illustration in this industry.

## Visual direction

- **Dark/light alternation**: navy hero → light process → navy audiences → light
  testimonials → dark studio → navy CTA. The rhythm keeps a long page scannable and makes
  the dark sections feel intentional rather than heavy.
- **Red used surgically**: eyebrows, primary buttons, step numbers, stat suffixes, the
  quote mark, active dots. Never as a background field.
- **Tabular-numeral animated counters** in the hero deliver the "Bloomberg meets community
  development" data-forward feel without stock photography.
- Subtle dot-grid texture in the hero and studio mock ties the homepage visually to the
  Structure Studio, so the tool feels like part of one product family.

## Implementing in WordPress

Three paths, in order of recommendation:

1. **Custom HTML page template (recommended).** Create a blank full-width template in
   your theme (or a child theme), paste the mockup's markup/CSS/JS in, and swap the nav
   and footer for your theme's `get_header()`/`get_footer()` if you want WP menus. This
   keeps the page pixel-identical to the mockup and loads no page-builder bloat.
2. **Rebuild in your page builder** (Elementor/Divi/Gutenberg) using the mockup as the
   spec. Expect compromises on the counter animation and testimonial tabs unless you add
   the mockup's JS in an HTML widget. Fine if non-developers must edit copy frequently.
3. **Hybrid:** build static sections in the builder and drop the testimonial carousel in
   as a single Custom HTML block (its markup, CSS, and JS are self-contained and
   copy-pasteable from the `#testimonials` section + the testimonial half of the script).

Performance notes regardless of path: self-host Greycliff CF with `font-display: swap`,
serve any project photos as WebP, and avoid carousel plugins — the built-in one is ~100
lines of dependency-free JS.

## Before launch checklist

- [ ] Replace placeholder hero stats with real figures (`data-target` attributes)
- [ ] Confirm permission to display CDE/investor names & logos in the trust bar
- [ ] Swap initials avatars for headshots where available
- [ ] Point CTAs at your real contact/scheduling flow (currently `mailto:`)
- [ ] Set the Structure Studio link to wherever the free tool is hosted
- [ ] Verify the "80 Acres" reference in the Truist quote — the quote mentions the
      project; confirm you want it attributed on your site as provided
