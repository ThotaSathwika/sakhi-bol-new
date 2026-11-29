# Sakhi Bol

**Your voice. Every patient's story. Better-connected community care.**

Sakhi Bol is a mobile-first, voice-first digital companion prototype for ASHA workers. It helps organize household visit notes, link fictional patient histories, and keep follow-ups visible while leaving clinical decisions with qualified professionals.

## Problem and solution

Paper registers and memory make it harder to revisit details gathered during community visits. Sakhi Bol demonstrates a review-first flow: capture notes by speech where supported or type them, review deterministic demo extraction, confirm the visit, and see it on the patient's longitudinal timeline.

## Intended users

ASHA workers, ANMs, PHC teams, authorized supervisors, and the communities they support. The included patient data is entirely fictional.

## Features

- Mission Control with today's route, patient counts, follow-ups, and human-review flags.
- Searchable patient registry and longitudinal visit timelines.
- Browser Web Speech API capture when available, manual notes, scripted demo transcript, editable transcript, and confirmation before saving.
- Deterministic, illustrative extraction of pregnancy duration, blood pressure, symptoms, and follow-up intent.
- Follow-up task creation/completion and natural-language lookup limited to the local demo records.
- Clearly labeled rule-based human-review alerts; no diagnoses, treatment recommendations, or automated clinical decisions.
- Activity reporting, illustrative charts, and print view.
- IndexedDB persistence on this device and online/offline status awareness.

## What is implemented vs simulated

Implemented: interactive single-page workflows, fictional seeded patient records, local IndexedDB persistence, browser online/offline indicator, browser speech-recognition integration when supported, manual entry, deterministic text extraction, task CRUD/status changes, patient history, local record query, and print dialog.

Simulated/illustrative: seeded activity totals and trend chart; clinical review threshold and alerts; sync queue/status. There is no remote server sync. The app does not claim speech recognition works offline. Browser speech recognition availability and language quality vary. No external AI provider is connected. Referral actions do not send anything.

Not implemented: production accounts/roles, server database, inter-device synchronization, official clinical schedules or guidelines, production referral delivery, regulatory certification, and validated clinical decision support.

## Architecture and technology

Next.js App Router, React 19, TypeScript, Tailwind CSS 4, Lucide icons. The interface is composed in `components/sakhi-app.tsx`; styling is in `app/globals.css`. Demo records and changes are stored in the browser's IndexedDB database `sakhi-bol-demo`. No API keys or third-party service credentials are required.

## Run locally

```bash
pnpm install
pnpm dev
```

Open http://localhost:3000. For the best chance of speech recognition, use a supported browser and grant microphone permission. If unavailable, use the typed notes or demo transcript.

## Docker Compose

```bash
docker compose up --build
```

Then open http://localhost:3000. The container uses the Next.js production server. To build without Docker, run `pnpm build` and then `pnpm start`.

## Environment variables

No environment variables are required for the demo. No `.env.example` is needed until an optional backend is added.

## Privacy and healthcare safety

This is a prototype using fictional demo records, stored in the current browser/device. It is not a substitute for official health records, qualified clinical judgment, or government-approved healthcare workflows. The sample review threshold is illustrative, not an official Indian guideline. Do not enter real patient information. Production use would require security, privacy, clinical governance, and jurisdiction-specific review.

## Roadmap

- Approved backend storage, identity, access boundaries, and auditable synchronization.
- Conflict-aware sync with manual review.
- Clinically governed rules and validated language support.
- Accessibility and offline testing on target Android devices.
- Authorized referral and reporting workflows.
