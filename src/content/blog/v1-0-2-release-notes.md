---
title: 'PerformX Custom Cursors v1.0.2 — Release Notes & WordPress Stack Guide'
description: 'Full changelog for PerformX Custom Cursors v1.0.2, featuring Elementor isolation, LiteSpeed Cache integration, and GPU-accelerated rendering.'
pubDate: 'Dec 05 2026'
heroImage: '/performx-banner.png'
---

Version **1.0.2** of **PerformX Custom Cursors** brings refined rendering performance and tighter compatibility with modern WordPress performance stacks (**WordPress + Elementor + LiteSpeed Cache**).

### What's New in v1.0.2
* **GPU-Composited Movement:** Uses `transform3d` hardware acceleration for fluid 60fps+ pointer tracking without layout reflows.
* **Elementor Live Editor Guard:** Automatically detects active Elementor editor iframes and pauses custom cursor rendering during page builds.
* **LiteSpeed Cache Layer Integration:** Automatically flushes relevant cache objects upon saving settings under *Settings > PerformX Cursors*.
* **Smart Input & Mobile Exclusion:** Restores default cursors over `<input>`, `<textarea>`, and `<select>` fields and disables initialization on touch-only viewports.

### Live Production Showcase
Explore how production sites running **WordPress + Elementor + LiteSpeed** use PerformX Custom Cursors:
* [PerformX Global Agency](https://performx.me/)
* [PerformX USA](https://performx.us)
* [Chicago SEO Company](https://seochicago.company)
* [Dubai Racking UAE](https://dubairacking.com)
