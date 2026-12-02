---
title: Give each Playwright run its own port and outDir, with Vite 8 --bypass-lock
kind: gotcha
applies_when: when two e2e runs (a hook's checks beside a reviewer's, or two sessions) share one checkout of a Vite 8 project, or a run fails with "Found another Vite preview process for this project" or "Found another Vite build process"
match: Found another Vite (build|preview) process
projects: all
evidence: 2026-12-02 digiskill DIGI-87 PR #3 (Stop-hook checks failed beside a reviewer's run; 4 parallel runs then passed 12 of 12)
last_validated: 2026-12-02
status: active
---

Vite 8 writes a lock under `node_modules/.vite/lock` and refuses a second `vite build` or `vite preview` of the same project; runs that share `dist/` or `test-results/` also break each other mid-test.
In `playwright.config.ts`, give each run its own port (`process.env.E2E_PORT ||= String(20000 + (process.pid % 20000))`, so workers inherit it), build and serve its own folder: `npm run build -- --outDir node_modules/.e2e-dist/${PORT} --emptyOutDir --bypass-lock && exec vite preview --outDir … --port ${PORT} --strictPort --bypass-lock`, and set `outputDir: test-results/${PORT}`.
Use `||=`, not `??=`: an empty `E2E_PORT=` gives port 0. A `globalTeardown` removes the run's build folder; Playwright writes `.last-run.json` after teardown, so clean passed result folders on the next run.
Bypass only where nothing is shared: Lighthouse or size scripts that build `dist/` should keep the lock and run one at a time.
Confirm: start four `npm run e2e` at once in one checkout; all pass and `node_modules/.e2e-dist/` is empty afterwards.
