# ASTRA Workspace Guidance

- Keep the interface institutional, evidence-focused and responsive. Do not present ASTRA as an official DRDO/RAC system.
- Keep Gemini credentials and calls on the server. Validate generated JSON and retain deterministic fallbacks.
- Enforce candidate ownership and administrator authorization in API handlers, not only in the client.
- Do not store webcam video or microphone recordings. Persist monitoring events only.
- Treat fallback answer scores as heuristic, not factual correctness or hiring advice.
- Run `npm run build` and `node --check server/src/index.js` after relevant changes.
