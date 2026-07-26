# Prioritized Fix List — House of Korea Performance Audit

---

## Impact vs. Effort Matrix

| Priority | Fix | Impact | Effort | Expected Outcome |
| :---: | :--- | :---: | :---: | :--- |
| **P1** | **Optimize Hero Image & Preload** — Convert `ChatGPT-Image-Jun-1-2026-08_15_35-PM.jpg` (712 KB PNG) to WebP at mobile-appropriate widths (600px mobile, 1000px desktop). Add `fetchpriority="high"`, responsive `srcset`, and `<link rel="preload">` for the LCP image. | **HIGH** | **LOW** | Reduces hero from 712 KB → 38.8 KB (**94.5% reduction**). Cuts mobile LCP from 5.8 s → ~0.6 s. |
| **P2** | **Eliminate Layout Shift (CLS)** — Set explicit CSS `aspect-ratio` on all image containers (hero, product thumbnails). Reserve fixed space for Trustpilot widget and Silktide consent banner so they don't push content when injected. | **HIGH** | **LOW** | Drops CLS from 0.28 → 0.00 (100% elimination of layout jumps). |
| **P3** | **Enable Cloudflare Edge HTML Caching** — Activate Cloudflare APO for WordPress or configure a Page Rule to cache the homepage HTML for guest/logged-out users. Change `Cache-Control` from `max-age=0` to `max-age=600`. | **HIGH** | **LOW** | Cuts TTFB from 601 ms → <100 ms globally. Every UK mobile visitor gets cached HTML from the nearest Cloudflare PoP instead of waiting for PHP/MySQL on the origin server. |
| **P4** | **Fix JavaScript Execution Strategy** — Exclude critical WooCommerce scripts from WP-Rocket's `RocketLazyLoadScripts` delay. Load Trustpilot, Klaviyo, Google Ads, and Jetpack Stats with standard `async`/`defer` flags instead of bulk-delayed execution. | **HIGH** | **MEDIUM** | Eliminates TBT spike (740 ms → <100 ms). Prevents the CPU freeze + layout shifts when users first interact with the page. |
| **P5** | **Switch to Native Image Lazy Loading** — Replace Jetpack's JS-based `data-lazy-src` lazy loading with browser-native `loading="lazy"`. Configure Jetpack CDN (`i0.wp.com`) to serve mobile-sized images (e.g., 400w for product thumbnails instead of 800w/1080w). | **MEDIUM** | **MEDIUM** | Removes JavaScript dependency for image loading. Saves ~60% bandwidth on product image grid for mobile users. |
| **P6** | **Remove Legacy Font Formats & Unused Icon Sprites** — Delete `.eot` and `.ttf` font files (IE11 legacy). Remove unused FontAwesome SVG sprites (`fa-solid-900.svg` at 918 KB, `fa-brands-400.svg` at 749 KB). Keep only `.woff2` format. | **MEDIUM** | **MEDIUM** | Eliminates ~2.18 MB of unnecessary font/SVG downloads. Reduces total page weight significantly. |
| **P7** | **Extract Critical CSS, Offload Unused CSS** — Configure WP-Rocket to generate external CSS files instead of inlining 234 KB of CSS into the HTML `<head>`. Extract only above-the-fold critical CSS inline, defer the rest. | **MEDIUM** | **HIGH** | Reduces HTML payload from 535 KB → <50 KB. Improves FCP by ~800 ms as the browser parses much less HTML before first render. |

---

## What We Would NOT Fix (Strategic Restraint)

Knowing what to leave alone is a critical part of any performance engagement. Fixing everything indiscriminately can break functionality, waste budget, or produce negative ROI. Below are explicit items we intentionally **skip** with clear justification:

### 🚫 SKIP 1: Remove or Self-Host Third-Party Tracking Scripts

**Scripts:** Trustpilot (`invitejs.trustpilot.com`), Klaviyo (`static.klaviyo.com`), Google Tag Manager, Google Ads, Jetpack Stats

**Why we skip it:** These scripts directly generate revenue — Trustpilot social proof increases conversion rates, Klaviyo drives email marketing revenue, and GTM/Google Ads track attribution. Removing them would hurt the business. Self-hosting third-party scripts violates most vendors' Terms of Service and breaks auto-updates.

**What we do instead:** Control *when* they load (P4 above — async/defer) rather than eliminating them entirely. This preserves business functionality while preventing main-thread blocking.

---

### 🚫 SKIP 2: Rebuild the Site Off WordPress/Elementor

**Why we skip it:** A headless React/Next.js rebuild or migration off Elementor would cost £15,000–£30,000+ and take 3–6 months with significant SEO migration risk. The current Elementor setup generates excessive DOM nodes (~1,500 elements on the homepage), but this is not a fixable issue without a full rebuild.

**What we do instead:** Optimise the assets *around* Elementor (image compression, CSS extraction, JS execution strategy, CDN caching). This delivers 90%+ of performance gains at <5% of the rebuild cost with zero downtime risk.

---

### 🚫 SKIP 3: Optimise the Logo File (`hok-logo-new-1-1.png`)

**Why we skip it:** At 5.95 KB (6,088 bytes), the logo is already well-optimised. Converting to SVG or WebP would save perhaps 2–3 KB — a negligible improvement compared to the 712 KB hero image. Engineering time is better spent on P1–P4 fixes above.

---

### 🚫 SKIP 4: Micro-Optimise Payment Gateway Scripts

**Why we skip it:** Payment scripts (Stripe, PayPal, Apple Pay) are loaded from external domains for PCI-DSS compliance. Attempting to inline, bundle, or modify these scripts would violate payment security standards and could disrupt checkout functionality.

**What we do instead:** Ensure payment scripts only initialise on cart/checkout pages, not the homepage.
