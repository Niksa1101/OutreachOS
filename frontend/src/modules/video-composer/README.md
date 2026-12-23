# `modules/video-composer/`

Generates personalized outreach videos in batches by overlaying one reusable
talking-head video onto many website screen recordings.

The UI arrived in P2: P0 built only the shell that hosts it, and P1 was a
headless render engine with no UI at all.

| Directory     | Owns                                                              |
| ------------- | ----------------------------------------------------------------- |
| `routes/`     | Route components: Campaigns, Campaign detail, Render Queue        |
| `components/` | Module-specific UI, composed from `core/ui` and shadcn primitives |
| `hooks/`      | Module-specific React hooks                                       |
| `api/`        | TanStack Query hooks over the generated client in `core/api`      |
| `state/`      | Zustand stores for ephemeral editor interaction state only        |
| `lib/`        | Plain TypeScript helpers: overlay geometry, trim, validation      |
