# ReoNet Media Storage agent instructions

Curated static media served by jsDelivr (and later Cloudflare R2). The workspace contract (no legacy, privacy, media rules, commits) is in FE `../reonet-reactnative/AGENTS.md`; the rules for this repo's files are in [README.md](README.md). `CLAUDE.md` imports this file.

## Rules

- Never commit user content, secrets, `.env*` or storage keys. Never commit a file that `node scripts/check-media.mjs` rejects; run it before every commit that touches media.
- Never rename or move a published file (databases store its jsDelivr URL); delete a file nobody uses (git history keeps it).
- Images are processed before they are added: orientation baked, all metadata removed, sRGB, downsized to the folder's limit, never cropped or padded (README table).
- Setup of R2 and Supabase Storage: [docs/STORAGE-SETUP.md](docs/STORAGE-SETUP.md).

## Docs upkeep

- Update the matching doc in the same commit as the change: a new folder gets a row in the README limits table and the directory list; a deleted batch of files gets a note like [docs/DELETED-2026-11-16.md](docs/DELETED-2026-11-16.md).
- Docs describe the current state only: no run ids, timings or session logs. Replace outdated text instead of adding next to it.

## Commits

- Conventional Commits (`type(scope): summary`), one logical change per commit, explicit paths only (`git commit -m <msg> -- <paths>`), never `--no-verify`.
- Never push, amend, rebase, force-push or delete branches unless the user asks.
