# ANIMAGIC AI Studio — combined project

This repository combines the React/Vite studio UI and the Node/Express Runway video API.

## What works in this build

- Responsive dashboard and five production workspaces: character memory, voice, translation, subtitles, and renderer.
- Character creation and UI settings work locally in browser state.
- The renderer submits a scene-generation job to the backend; the backend validates it and, when a Runway key is configured, submits a provider task.
- API health status is shown in the renderer.
- One service can serve the built website and API together.

## Important limits — not a finished production SaaS

The voice, translation, subtitle-generation, persistent character database, authentication, payments, and final multi-scene/15-minute FFmpeg assembly are not implemented as live services. Their screens are workflow prototypes. Character/project state is not persisted. Video jobs are stored in process memory and disappear on restart. Provider output URLs are temporary and are not copied to owned storage. The current API creates one short scene task per request; it does not render a 15-minute film. Validate the configured Runway model name, supported durations, ratios and account access against current Runway documentation before spending credits.

Do not promise users 15-minute one-click output until you add a durable queue, database, object storage, media/FFmpeg workers, retries, usage limits and end-to-end tests.

## Requirements

- Node.js 20 or newer
- npm
- Optional: Runway developer account and API key for actual video generation

## Run locally

```bash
cp .env.example .env
# Edit .env and add RUNWAYML_API_SECRET if you want provider generation.
npm install
npm run dev
```

Open the Vite URL shown in the terminal (normally http://localhost:5173). The API runs on http://localhost:8080.

## Production build and single-service run

```bash
npm install
npm run build
npm start
```

The server serves `client/dist` and API routes on the same port. Set `PORT` using your hosting provider's environment variables.

## Deploy (Render example)

1. Create a GitHub repository and upload this project (do not upload `.env`).
2. In Render, create a **Web Service** connected to the repository.
3. Build command: `npm install && npm run build`
4. Start command: `npm start`
5. Add environment variables: `RUNWAYML_API_SECRET`, `RUNWAY_MODEL` (a model enabled for your account), and `CORS_ORIGINS` set to your deployed site origin. `PORT` is normally supplied by Render.
6. Deploy, then open `/api/health`. It should return `ok: true`.
7. Test a single short scene before enabling public access. Monitor provider costs.

Other Node hosts can use the same build/start commands. For a custom domain, configure DNS and HTTPS in the hosting dashboard.

## Before public launch

- Add authentication and project ownership checks to every API route.
- Replace in-memory jobs with PostgreSQL plus a durable queue (e.g. Redis/BullMQ).
- Store generated assets in S3-compatible object storage; copy provider URLs immediately.
- Add FFmpeg workers to concatenate scenes, mix voice/music, align subtitles, and export MP4/MOV.
- Implement voice/TTS, translation, speech-to-text/subtitle alignment, and consent controls for voice cloning.
- Add payment provider integration, subscription entitlements, quotas, rate limits, abuse prevention, cancellation and refunds.
- Add privacy policy, terms, content policy, data deletion/export, security review, monitoring, backups and end-to-end tests.
- For Google Play, package the mobile client separately (e.g. Capacitor or React Native), complete Play Console testing, privacy/data-safety disclosures, app signing and store listing. The current deliverable is a responsive website, not a signed Android APK/AAB.

## API

- `GET /api/health`
- `POST /api/video-jobs`
- `GET /api/video-jobs/:id`
- `GET /api/video-jobs/:id/scenes`
- `POST /api/video-jobs/:id/retry`
