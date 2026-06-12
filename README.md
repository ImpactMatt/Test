# NMTC Structure Studio — Free Version

A free, embeddable version of the Impact Marketplace NMTC Structure Studio, built as a
**single self-contained HTML file** (`nmtc-structure-studio-free.html`). No build step,
no frameworks, no external dependencies — it works anywhere you can host a static file.

## What's in the free version

- Full interactive structure diagram: capital sources → leverage lender → investment fund → Sub-CDE → QALICB
- One CDE allocation with live QEI, credit price, fee, and reserve inputs
- Capital stack routing (leverage vs. direct-to-QALICB) with one-click rebalancing
- Draggable boxes, click-to-edit amounts on the diagram, live-recomputing wires and totals
- 7-year deal summary

## What's gated behind the CTA (full Studio)

- Multiple CDE allocations / blended pricing
- Save & share scenarios
- Export term sheets & structure PDFs
- Side-by-side scenario comparison

## Configure the CTA link

Open `nmtc-structure-studio-free.html` and edit the `CTA_URL` constant near the top of the
`<script>` block (it includes UTM parameters so you can track signups from the tool):

```js
var CTA_URL = "https://impactmarketplace.com/signup?utm_source=structure-studio-free&...";
```

## Embedding in WordPress

### 1. Host the file

WordPress blocks `.html` uploads in the Media Library by default, so host the file one of
these ways:

- **Your web server** — upload via SFTP/cPanel to e.g. `/wp-content/uploads/tools/nmtc-structure-studio-free.html`
- **GitHub Pages** — push this repo and enable Pages; the file gets a public URL for free
- **Any CDN or static host** (Netlify, Cloudflare Pages, S3, etc.)

### 2. Embed with an iframe

Add a **Custom HTML block** to any page or post and paste:

```html
<iframe
  src="https://YOUR-HOST/nmtc-structure-studio-free.html"
  title="NMTC Structure Studio — Free"
  style="width:100%; height:880px; border:0; border-radius:12px; overflow:hidden;"
  loading="lazy">
</iframe>
```

A height of 850–950px works well on desktop. On mobile the tool stacks the sidebar above
the canvas automatically.

### Optional: full-width landing page

For a dedicated landing page, use a full-width page template and:

```html
<iframe
  src="https://YOUR-HOST/nmtc-structure-studio-free.html"
  title="NMTC Structure Studio — Free"
  style="width:100%; height:calc(100vh - 120px); border:0;"
  loading="lazy">
</iframe>
```

(Adjust `120px` to your theme's header height.)

## Brand

Navy `#1F2334` · Red `#EE4E54` · Slate `#505D75` · Gray `#BFBFBF` ·
Greycliff CF with Arial fallback. If Greycliff CF is loaded on the parent site it will
not cascade into the iframe; to use it inside the tool, add your `@font-face` rules to
the `<style>` block in the HTML file.
