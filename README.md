# Yuvraj Singh — Portfolio

Software & AI/ML Engineer portfolio showcasing hybrid AI security agents, automation workflows, real-time messaging architecture, and quantum key distribution research.

**Live:** https://portfolio-2-three-mauve.vercel.app

## Built with

Plain HTML, CSS and JavaScript, with no framework and no build step. Set in [Anton](https://fonts.google.com/specimen/Anton) and [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) and deployed on Vercel.

## Highlights

- **Motion:** intro loader, scroll reveals, stat count-ups and a looping hybrid pipeline trace, all respecting `prefers-reduced-motion`.
- **Build log:** GitHub contribution graph drawn from a snapshot embedded in the page and refreshed live via the public contributions API.
- **Toolkit:** interactive skill categories animated with View Transitions where supported.
- **Projects:** Sentri (Hybrid AI Code Security Bot), Signal Clone, QKD Simulation Platform, and Customer Churn Prediction Engine.

## Run locally

```bash
git clone https://github.com/XxLiebexX/Portfolio.2.git
cd Portfolio.2
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Project structure

| Path | What's in it |
| :--- | :--- |
| `index.html` | Page content grouped by section |
| `styles.css` | Editorial theme, palette variables, layout & animations |
| `script.js` | Loader, scroll reveal, stat counters, toolkit & pipeline trace |
| `activity.js` | GitHub contribution graph renderer & API refresh |
| `img/` | WebP screenshots for Sentri, Signal Clone, QKD, and Churn Predictor |
| `Yuvraj_Singh_Resume.pdf` | Latest résumé PDF |
| `vercel.json` | Vercel static hosting and cache headers |
