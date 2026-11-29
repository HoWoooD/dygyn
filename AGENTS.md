# dygyn

Hugo static site for Игры Дыгына results, deployed to GitHub Pages from `main`. Hugo v0.147.2 extended (brew-installed locally; CI pins the same version).

## Setup

- `themes/PaperMod` is a **git submodule**. After cloning: `git submodule update --init --recursive` (or `git clone --recurse-submodules`). Without it, the build fails/looks wrong.
- `public/` and `resources/` are gitignored build output — never commit them.

## Commands

- `hugo server -D` — local dev server with drafts at http://localhost:1313/
- `hugo` — build to `./public`
- `hugo --minify` — production build (what CI runs)
- No lint/test/typecheck commands exist; there is no `package.json`.

## Content

- One file per year: `content/posts/YYYY.md`, TOML front matter delimited by `+++`.
- Custom shortcodes in `layouts/shortcodes/`: `winner-card`, `ranking-table`, `sport-tabs`.
- Winner photos go in `static/images/winners/YYYY-name.jpg` (square, 400x400+).
- Custom CSS: `assets/css/extended/rankings.css`.
- Scoring is inverse: lower total points (`очко`) = better placement.

## Deployment

Push to `main` → `.github/workflows/hugo.yml` builds with `hugo --minify` (submodules checked out recursively) and deploys to GitHub Pages. The site is live at `dygyn.com` (custom domain via `CNAME`).

## Conventions

- All content is Russian (with Sakha/Yakut sport names: тутум, мас, ох, суруру, хапсаҕай, таас).
- Existing instruction source: `.github/copilot-instructions.md` (covers shortcode usage in detail — read it before editing content).
- No tests or CI beyond the Pages deploy workflow.

## Local agent skills (OpenCode)

Installed in `.opencode/skills/` inside this repository:

- `hugo-expert` — Hugo best practices: templates, themes, config/modules, performance, deploy/CI, upgrades. Uses `.opencode/skills/hugo-expert/scripts/detect_hugo.py` to pin the repo's Hugo version (detects `hugo.yaml`, `HUGO_VERSION` in CI). Requires `find-docs`/Context7 (available via MCP in `opencode.json`).
- `hugo-write-post` — write a new post matching the author's style. Requires companion skill `social-content` (not installed) — prose generation won't work without it. `.opencode/skills/hugo-write-post/scripts/analyze_style.py` works standalone to extract conventions from existing posts.

Use `detect_hugo.py` before asserting Hugo version-specific behavior; CI pins Hugo 0.147.2 extended.

