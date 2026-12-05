# AGENTS.md

Working agreements and project context for this repository. Every Antigravity session loads this file automatically; follow it closely.

## Commits

- Conventional commits, lowercase after the colon: `type(scope): subject`. Types in use: `feat`, `fix`, `style`, `docs`, `ci`, `chore`, `perf`, `copy`.
- Subjects state the decision in domain language ("make the pill tokens win the cascade"), not the file operation ("update CSS").
- Add a 2-3 sentence body whenever the commit encodes a judgment call: why this approach and what the old behavior did wrong.

## Branching and PRs

- `dev` is the default branch and integration target. Feature PRs merge into `dev`; nothing merges into `main` except release PRs built from `dev`.
- Never commit directly to `main` or `dev`.
- One branch and one PR per cohesive change (`fix/...`, `feat/...`, `style/...`, `docs/...`, `chore/...`), branched off `dev`.
- Squash experimental churn before pushing so public history reads as decisions, not retries. Iterate locally on media and README experiments and land one clean commit.
- Worktrees live under `.claude/worktrees/` (kept out of git status via `.git/info/exclude`).

## Pull Requests (mandatory)

Same convention as PageAura so PRs across both repos stay uniform.

- Fill `.github/PULL_REQUEST_TEMPLATE.md` for real on every PR: Summary, Risk map (declared tier `low`/`medium`/`high` plus agent stats; flag outlier agent time on a simple change as an architecture smell), Review focus (file pointers with line ranges and a time estimate), Verification (concrete evidence, not claims), and Media.
- When passing `--body` to `gh pr create`, reproduce the template sections exactly.
- Ed reviews on GitHub and merges. The agent never merges unless Ed explicitly authorizes a specific merge.
- Anything with a visual surface gets before/after screenshots or a short clip captured during verification: compact JPEGs or MP4s (~2 MB budget per PR), committed on the PR branch under `docs/pr-media/<topic>/` and embedded with commit-SHA raw URLs (this repo is public, so raw image links render inline).
- **Video media rule**: raw-URL MP4s do not render as inline players in GitHub PR bodies, and GitHub strips `<video>` tags except for real `github.com/user-attachments` assets. When embedding an inline PR video (Ed wants a real player, not a GIF), upload the MP4 through the PR edit form's hidden file input in the browser, harvest the inserted `https://github.com/user-attachments/assets/<uuid>` URL from the textarea, and write the final PR body with `gh pr edit --body-file` (the web editor's Update button can drop the asset line, while the uploaded asset persists).
- PR prose matches commit voice: plain sentences and bullets, domain language, no heading stacks beyond the template sections, no em dashes, no emojis.

## Verification

There is no automated test suite. Before opening or updating any PR:

```bash
npm run lint && npm run build
```

- Visual and interactive changes also require a real browser check (`npm run dev` or `npm run preview`, see `.agents/skills/verify/SKILL.md`).
- For 3D scene or shader changes, verify with canvas pixel sampling and console checks (`preserveDrawingBuffer` stays enabled for this reason; `THREE.Clock` and `PCFSoftShadowMap` deprecation warnings from `three` are expected noise, not regressions).
- Run an independent Codex review (`high` reasoning effort) before calling any PR merge-ready. Address findings or dismiss them with reasons, and re-review if commits are added afterward.

## Deployment

- `main` carries the deployed site and nothing else. Dev-only tools, PR media, and agent configs stay on `dev`.
- `.github/dev-only-paths.txt` is the single source of truth read by both `scripts/release-to-main.mjs` (strips listed paths) and `.github/workflows/main-stays-clean.yml` (fails PRs/pushes to `main` if any listed path leaks through). Current dev-only paths: `scripts/`, `docs/`, `.claude/`, `AGENTS.md`, `.agents/`.
- Never open a direct `dev` to `main` PR. Build releases with:

```bash
node scripts/release-to-main.mjs          # or --dry-run to inspect first
```

- **Dry-run gotcha**: `--dry-run` leaves you checked out on the `release/<sha>` branch where `scripts/` has been stripped, so running `node scripts/release-to-main.mjs` again from that branch fails with `Cannot find module`. Switch back to `dev` before the real run, or push the dry-run release commit directly (it is identical by construction).
- Vercel project `edwardkiboma` auto-deploys `main` to `edwardkiboma.com` (apex and `www` serve directly). `dev` and feature branches get Vercel preview URLs.

## Portfolio Context and Settled Decisions

Do not re-litigate these unless Ed raises them himself:

- **Identity**: Edward (Eddie) Kiboma presents as a full-stack developer with applied AI (not "creative developer"). Based in New York / New Jersey. Always write "Tufts School of Engineering" (CS '25), not just "Tufts".
- **Stax framing**: Single title `Software Engineer` (`2026 - Present`) everywhere across the site and resume. Do not re-raise unpaid or side-project framing.
- **Lobby copy, portrait, and typography**: Display font is Bricolage Grotesque (structured via `--font-display` for a future Goodman swap) paired with Newsreader (serif); ARP was tried and rejected. Portrait hover is tilt-to-straighten only. The lobby portrait caption reads `The developer in question w/ Lil Penelope (doggy)` (updated in PR #60). Avoid generic glowing-dot "AI" accents; prefer theme-grounded fixtures like the elevator hall lantern. Check with Ed before changing the portrait hover, caption, fonts, or identity line.
- **Portfolio backdrop**: Ed rejected the "smoked bronze cabin" swap. Keep `PortfolioBackdrop.jsx` (void, golden blobs, grain).
- **Current site shape**: Landing page is a 3D React Three Fiber elevator hall (midnight espresso wall `#2E261D`, floor `#191410`, custom Lightformer environment, N8AO + selective bloom + vignette, AgX tone mapping, cylinder sconces, symmetric terracotta plants, subtle cursor parallax, elevator sound design in `src/components/ElevatorSounds.js`, decorative 30s cab timer in `CabTimer.jsx`). Riding the elevator opens a one-way 4-floor portfolio modal (`Lobby`, `Projects`, `About`, `Contact`) driven by `src/config/portfolioContent.js` (currently 11 projects including Trailblazer as a NASA Space Apps 2026 Global Nominee, PageAura, cua-driver Fork with `/cua`, Showdown Copilot, Keep My SNAP with `/keep-my-snap/demo`, Kemuma Studio, Daily Bread with a 3D GLB logo turntable, Hone, Potencia, Water Sim, and ACE++).
- **Public resume source**: `public/resume.pdf` is a copy of `~/projects/dossier/applications/general/resume.pdf` (maintained via the `apply` skill's "Publishing the general page to the site" workflow). When the dossier ledger changes something the general page renders, rebuild, inspect, blind-review, and copy it into this repo on a branch off `dev`.

## Lighting Lab and 3D Asset Workflow

- **Lighting Lab sync**: Ed art-directs the 3D scene at `http://127.0.0.1:5174/?tools=1` (note `127.0.0.1` and port `5174`, not `localhost`). Plain visitors never read or write the `elevator-experience-tuning` localStorage key (only `?tools` / `?tune` persists tuning; the separate `elevator-sound-muted` key in `ElevatorSounds.js` does persist for visitors). Before committing tuning defaults or treating `src/config/elevatorSetup.js` as ground truth, diff browser localStorage (per origin) against `elevatorSetup.js` and sync. Exclude runtime keys (`previewMode`, `sequenceRunId`, `mirrorFxPreviewRunId`, `doorOpen`) and ignore stale keys from removed features (such as `portfolioScreen*`). Keep the Lighting Lab working behind `?tools` / `?tune`.
- **3D prop pipeline**: Poly Haven API requests need a custom `User-Agent` (default urllib gets 403). Optimize GLBs with `gltf-transform optimize --compress draco --texture-compress webp --texture-size 1024 --simplify-error 0.002` (0.01 shreds thin leaves; 512px textures read muddy up close). The Draco decoder is vendored at `public/draco/` and `useGLTF` takes `'/draco/'`. Mount props after the elevator's first rendered frame inside per-prop error boundaries so a broken asset never takes down the Canvas.

## Deferred Queue (Not Started)

Pick from these when Ed asks what to work on next:

- **README rewrite**: `README.md` is still the default Vite template even though the portfolio links directly to this repo.
- **Lobby "Previously" strip**: Stax Labs is not in `COMPANIES` yet because Stax only has a gradient icon (`~/projects/stax/frontend/public/staxlogo-cropped.png`) that clashes with the monochrome wordmark row; adding it is Ed's design call.
- **LinkedIn custom URL**: `CONTACT.linkedin` displays `linkedin.com/in/edward-kiboma` while linking to `edward-kiboma-697578245`. Fix is Ed claiming the custom slug on LinkedIn, not a code or resume edit.
- **Project media and content polish**: `Hone`, `Potencia Tutor Chatbot`, and `Water Purification Sim` still lack stage media/posters; several projects still lack a concrete metric; optional call on renaming the `About` floor to `Experience`.
- **3D hall dressing and perf**: Framed Tufts print (slot reserved in `HallArchitecture.jsx`), ceiling soffit with door downlights (strongest remaining focal upgrade), console table with ceramic vases, rug runner, cab interior polish, and a `PerformanceMonitor` tiering pass.
- **Parked branch**: `door-gap-arrival` remains unmerged locally.
