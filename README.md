# FramePulse Studio

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-22d3ee?style=for-the-badge)](https://phongdg259.github.io/framepulse-studio/)
[![Zero Uploads](https://img.shields.io/badge/Privacy-100%25%20Client--Side-10b981?style=for-the-badge)](https://phongdg259.github.io/framepulse-studio/)

**Zero-server 4K screenshot beautifier, syntax-highlighted code-card generator, and 60fps auto-zoom demo video studio built with pure HTML5 Canvas & MediaRecorder.**

Stop paying $89–$229/year for cloud mockup subscriptions. Open the web app, paste any screenshot (`Ctrl+V`) or switch to Code Card mode, aim the auto-zoom focal point, and export right in your browser.

![FramePulse Studio Cover](./gumroad-cover-1280x720.png)

## Live Links
- **Free Interactive Web Studio**: [https://phongdg259.github.io/framepulse-studio/](https://phongdg259.github.io/framepulse-studio/)
- **Screen Studio / Shots.so Alternative Comparison**: [https://phongdg259.github.io/framepulse-studio/alternatives.html](https://phongdg259.github.io/framepulse-studio/alternatives.html)
- **Offline Carbon / Ray.so Code-to-Image Guide**: [https://phongdg259.github.io/framepulse-studio/code-to-image.html](https://phongdg259.github.io/framepulse-studio/code-to-image.html)
- **OpenGraph (1200×630) & Product Hunt Generator**: [https://phongdg259.github.io/framepulse-studio/opengraph-generator.html](https://phongdg259.github.io/framepulse-studio/opengraph-generator.html)
- **Pro Solo License ($29 one-time)**: [https://framepulsestudio.gumroad.com/l/dfvxdy](https://framepulsestudio.gumroad.com/l/dfvxdy)
- **Founder & Agency Bundle ($59 one-time — +3 Landing Page Templates)**: [https://framepulsestudio.gumroad.com/l/txoscxc](https://framepulsestudio.gumroad.com/l/txoscxc)

## What's Inside Free vs Pro
| Feature | Free Web Studio | Solo Pro ($29 Once) | Founder Bundle ($59 Once) |
|---|---|---|---|
| Screenshot & Code Card Mode | ✅ | ✅ | ✅ |
| Live 60fps Auto-Zoom Preview | ✅ | ✅ | ✅ |
| 1080p PNG Export | With subtle badge | Watermark-free | Watermark-free |
| 4K Retina PNG & 60fps WebM Video Export | — | ✅ | ✅ |
| Curated Gradient & Editorial Themes | 8 starter themes | All 50 themes | All 50 themes |
| Offline Single-File HTML App (`file://`) | — | ✅ | ✅ |
| Zero-Dependency Node.js Batch CLI | — | ✅ | ✅ |
| Commercial Multi-Client License + 3 Landing Pages | — | — | ✅ |

## Batch CLI Preview (Included in Pro & Founder Bundle)
```bash
# Generate a 1200x630 OpenGraph card with zero npm dependencies
node cli/framepulse.mjs render --preset og --theme aurora-pulse --title "My App" --output og.png

# Batch frame screenshots for Product Hunt (1270x760)
node cli/framepulse.mjs batch --dir ./screenshots --out ./framed --preset ph --theme midnight-indigo
```

---
*Built & shipped with $0 server cost on GitHub Pages.*
