---
title: Run vercel git disconnect after vercel link when deploys must stay by hand
kind: gotcha
applies_when: when running `vercel link` (or a first `vercel deploy`) in a repo that has a GitHub remote, for a project meant to deploy only from the CLI
match: \bvercel\s+link\b
projects: all
evidence: 2026-12-02 digiskill DIGI-88 PR #4 (link connected the GitHub repo with production branch main; a hard review caught it before the first push)
last_validated: 2026-12-02
status: active
---

`vercel link --yes` in a checkout with a GitHub remote creates the project and silently connects that repo: every push then builds a preview, and a merge to the production branch deploys production with no Verify gate.
It also writes `.env.local` with a Vercel token; keep `.env*` and `.vercel` gitignored.
Right after the link, before any push: `vercel git disconnect --yes --scope <team>`.
A project's first deployment becomes production, even without `--prod`, and its production alias is public; say so, and ask the owner whether to keep it public.
Why: the repo's rules said a merge publishes nothing, while the link had made every merge a production deploy.
Confirm: `vercel project inspect <name> --scope <team>` shows no GitHub link, and after a push `vercel ls <name>` lists no new deployment.
