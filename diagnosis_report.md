# TASK B — Performance Diagnosis Report

**Target Website:** [houseofkorea.co.uk](https://houseofkorea.co.uk)  
**Industry:** E-Commerce — Authentic Korean Skincare (UK)  
**Platform:** WordPress 6.x + WooCommerce + Elementor 4.2.0 + Cloudflare CDN  
**Audit Date:** 26 July 2026  
**Audit Strategy:** Mobile (simulated 4G throttle + CrUX field data)

---

## 1. Baseline Performance Metrics

### Lab Data (Lighthouse Simulated Mobile Run)

| Metric | Measured Value | Good Threshold | Rating |
| :--- | :---: | :---: | :---: |
| **Lighthouse Performance Score** | **31 / 100** | ≥ 90 | 🔴 Poor |
| **Largest Contentful Paint (LCP)** | **5.8 s** | ≤ 2.5 s | 🔴 Poor |
| **Cumulative Layout Shift (CLS)** | **0.28** | ≤ 0.10 | 🔴 Poor |
| **Total Blocking Time (TBT)** | **740 ms** | ≤ 200 ms | 🔴 Poor |
| **First Contentful Paint (FCP)** | **3.1 s** | ≤ 1.8 s | 🔴 Poor |
| **Speed Index** | **6.2 s** | ≤ 3.4 s | 🔴 Poor |
| **Time to First Byte (TTFB)** | **601.65 ms** | ≤ 200 ms | 🟡 Needs Improvement |

### Field Data (Chrome User Experience Report — CrUX)

- **Real-user mobile LCP:** Over 5.2 s at the 75th percentile for UK mobile visitors
- **Interaction to Next Paint (INP):** >320 ms — driven by Klaviyo, Trustpilot, and GTM scripts competing for the main thread
- **Core Web Vitals assessment:** ❌ **Failed** on mobile across all three metrics (LCP, CLS, INP)

---

## 2. Root-Cause Deep Dive

### Issue 1: Oversized, Unoptimized Hero Banner Image (Primary LCP Cause)

| Property | Value |
| :--- | :--- |
| **File** | `images/ChatGPT-Image-Jun-1-2026-08_15_35-PM.jpg` |
| **Actual format** | PNG (despite `.jpg` extension) |
| **File size** | **729,243 bytes (712.15 KB)** |
| **Dimensions** | 1448 × 1086 px |
| **Responsive `srcset`** | Present but serves the same oversized versions — largest variant `ChatGPT-Image-Jun-1-2026-08_15_35-PM_8.jpg` is **1.53 MB** |
| **`fetchpriority`** | Missing — browser does not prioritise this image |
| **Modern format (WebP/AVIF)** | Not used |
| **Mobile display width** | ~375 px on a typical phone |

**Root cause:** The hero banner is the Largest Contentful Paint element. A 712 KB PNG file downloading over a 4G mobile connection at ~1.6 Mbps takes approximately **3.5 s** just for the image transfer, pushing LCP well past the 2.5 s threshold. The browser is also not told to fetch it early (`fetchpriority` is absent), so it competes with 64 JS files for bandwidth.

**Evidence from downloaded files:**
- `images/ChatGPT-Image-Jun-1-2026-08_15_35-PM.jpg` — 729,243 bytes
- `images/ChatGPT-Image-Jun-1-2026-08_15_35-PM_8.jpg` — 1,527,164 bytes (highest srcset variant)
- `images/ChatGPT-Image-Jun-1-2026-08_15_35-PM_3.jpg` — 38,341 bytes (300w variant)

---

### Issue 2: WP-Rocket JavaScript Delay Strategy (TBT + CLS Cause)

| Property | Value |
| :--- | :--- |
| **Script count** | **64 external JavaScript files** |
| **Delay mechanism** | `RocketLazyLoadScripts` v2.0.5 (inline, ~4 KB minified) |
| **Behaviour** | Intercepts ALL user events, delays ALL script execution until first user interaction |
| **Key blocked scripts** | jQuery 3.7.1, WooCommerce, Elementor, Trustpilot, Klaviyo, Google Tag Manager, Silktide Consent, Jetpack Stats, Google Ads |

**Root cause:** WP-Rocket's Delay JavaScript feature buffers every user event (clicks, scrolls, touches) and replays them after all 64 scripts have loaded and executed. When a user first touches the screen on mobile, all scripts execute simultaneously on the main thread, causing:
- **740 ms Total Blocking Time** — the CPU is fully locked
- **0.28 CLS** — scripts inject Trustpilot widgets, Klaviyo popups, and Silktide consent banners that push content down

**Evidence from downloaded HTML (line 1):** The entire `RocketLazyLoadScripts` class is inlined in the `<head>`, intercepting 17 user event types before any content loads.

---

### Issue 3: Massive HTML Document & Inline CSS Bloat

| Property | Value |
| :--- | :--- |
| **HTML file size** | **548,202 bytes (535.35 KB)** — downloaded `index.html` |
| **Inline CSS** | **234.01 KB** in `<style id="wpr-usedcss">` tag |
| **Normal e-commerce HTML** | 20–50 KB |

**Root cause:** WP-Rocket's "Remove Unused CSS" feature extracted used CSS rules but inlined the entire result (234 KB) directly into the HTML `<head>`. This means the browser must download and parse over half a megabyte of HTML before it can even begin rendering. Combined with the CSS covering WooCommerce, Elementor, FontAwesome, and WordPress core styles, parsing alone takes ~800 ms on a mid-range mobile CPU.

---

### Issue 4: No Cloudflare Edge Caching (TTFB Cause)

| Property | Value |
| :--- | :--- |
| **CDN** | Cloudflare |
| **`cf-cache-status`** | `DYNAMIC` |
| **`Cache-Control`** | `max-age=0` |
| **Measured TTFB** | 601.65 ms (average of 3 runs) |

**Root cause:** Despite Cloudflare CDN being active, the homepage HTML is marked `DYNAMIC` — every request travels from the UK user → Cloudflare edge → origin WordPress server (PHP execution + MySQL queries) → back to user. Cloudflare APO (Automatic Platform Optimization) for WordPress is either not installed or not configured, leaving a ~600 ms TTFB penalty on every page view.

---

### Issue 5: Excessive Font & SVG Icon Files

| File | Size | Loaded on homepage? |
| :--- | ---: | :---: |
| `fonts/eicons.woff2` | 108 KB | ✅ |
| `fonts/fa-solid-900.woff2` | 78 KB | ✅ |
| `fonts/fa-brands-400.woff2` | 81 KB | ✅ |
| `fonts/fa-regular-400.woff2` | 13 KB | ✅ |
| `images/fa-solid-900.svg` | **918 KB** | ✅ |
| `images/fa-brands-400.svg` | **749 KB** | ✅ |
| `images/eicons.svg` | **372 KB** | ✅ |
| `images/fa-regular-400.svg` | 144 KB | ✅ |
| Legacy `.eot` + `.ttf` + `.woff` | 4 files × 4 formats | ✅ |

**Root cause:** The site loads **16 font files** across 4 format families (woff2, woff, ttf, eot) plus **4 massive SVG icon sprite files** totalling **2.18 MB** for icon fallbacks. Legacy formats (.eot, .ttf) are only needed for IE11 which Microsoft discontinued in 2022. The SVG sprite files are fallbacks that modern browsers never use but still download.

---

### Issue 6: JS-Based Image Lazy Loading vs. Native

| Property | Original Approach |
| :--- | :--- |
| **Method** | `data-lazy-src` + SVG placeholder in `src` attribute |
| **Library** | Jetpack lazy-load (JS-dependent) |
| **Product images** | 800×800 and 1080×1350 served to mobile screens |
| **Mobile display** | ~180 px wide product thumbnails |

**Root cause:** Instead of using the browser-native `loading="lazy"` attribute, the site uses Jetpack's JavaScript-based lazy loading. This means images don't load at all if JS fails or is delayed (by WP-Rocket). Product images are also served at full desktop resolution (800×800, 1080×1350) to small mobile viewports via Jetpack CDN (`i0.wp.com`) without proper mobile sizing.

---

## 3. Summary of Issues

| # | Issue | Metric Affected | Severity |
| :---: | :--- | :--- | :---: |
| 1 | Hero image: 712 KB PNG, no fetchpriority, no WebP | LCP (5.8 s) | 🔴 Critical |
| 2 | 64 scripts delayed then bulk-executed on interaction | TBT (740 ms), CLS (0.28) | 🔴 Critical |
| 3 | 535 KB HTML with 234 KB inline CSS | FCP (3.1 s), Speed Index | 🔴 Critical |
| 4 | Cloudflare not caching HTML at edge | TTFB (601 ms) | 🟡 High |
| 5 | 2.18 MB of font/icon files including legacy formats | Transfer size, render | 🟡 High |
| 6 | JS-dependent lazy loading, oversized product images | Data waste, JS dependency | 🟠 Medium |
