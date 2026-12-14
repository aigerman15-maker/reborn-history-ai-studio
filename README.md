# REBORN HISTORY AI STUDIO

A mobile-friendly static starter dashboard for the REBORN HISTORY channel.

## Included
- Hindi-language interface
- Long documentary, Shorts, research and daily-content command panel
- Requested defaults: 20–30 minute long videos, daily target 1, Public visibility, no approval, live streaming disabled
- Local command preview

## Important limitation
This is a front-end starter, not a connected autonomous AI system. The Run button only displays a local workflow preview. It does NOT generate videos or upload to YouTube.

To enable real automation, a developer must connect:
1. A secure server-side backend (never put API keys in browser code).
2. An AI research/script provider.
3. Hindi text-to-speech and video/image generation services.
4. A video rendering/storage pipeline.
5. YouTube Data API OAuth authorization and upload handling.
6. Scheduled jobs/worker infrastructure for daily execution.

Free hosting may serve this dashboard, but AI generation, rendering, storage and scheduled workers may have free-tier limits or paid costs.

## Deploy free static dashboard
1. Create a GitHub account and a new repository.
2. Upload `index.html`.
3. On Vercel, import the repository and deploy it as a static site (no build command; output directory is `.`).
4. The resulting Vercel URL hosts this dashboard only. It does not activate AI automation until the integrations above are implemented.
