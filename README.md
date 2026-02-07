# NeuralGen (fixed build)

This is a clean Vite + React + TypeScript project you can deploy to Vercel.

## Quick start (local)
```bash
npm install
npm run dev
```

## Vercel
- Framework Preset: **Vite**
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

### Environment Variables (Vercel → Project → Settings → Environment Variables)
- `VITE_OWNER_PASSWORD` (recommended: change from default immediately)
- `VITE_LUMA_API_KEY` (optional placeholder for your generator pipeline)

## Notes
- Owner login:
  - Email: `owner@neuralgen.ai`
  - Password: `VITE_OWNER_PASSWORD` (defaults to `neuralai2026` if not set)

- This build ships **frontend-only** auth for simplicity. For real security & multi-device accounts:
  swap auth to Supabase/Clerk/Auth0 and run password resets from the server.

## Files
- `src/App.tsx` — UI + simple routing + disclaimer + settings + generator UI
- `src/lib/auth.ts` — frontend-only auth layer with owner bypass
- `src/lib/generate.ts` — demo generator stub
