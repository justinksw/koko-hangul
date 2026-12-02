# GitHub Pages · koko-hangul

**Live URL:** https://justinksw.github.io/koko-hangul/

## Production deployment (current)

The public site is **live** and is served from branch **`main`** at the repository root (`/`).

### GitHub Pages settings

1. GitHub → **Settings** → **Pages**
2. **Build and deployment** → Source: **Deploy from a branch**
3. Branch: **`main`** / **`/` (root)**

Pushing to `main` updates the live site when GitHub Pages finishes building. There is no preview banner on production pages.

### Local preview

```bash
cd /path/to/koko-hangul
python3 -m http.server 8080
# open http://localhost:8080/  (table at /table/)
```

Project Pages base path `/koko-hangul/` applies only on `*.github.io`; local root `/` is fine for layout checks.

## Data

- Source YAML: `briefs/substance-hangul-v3.yaml` (canonical; older versions in `briefs/`)
- Runtime JSON: `data/hangul.json` (generated from YAML; regenerate if substance changes)

Regenerate:

```bash
python3 scripts/yaml-to-json.py
```

(or copy the inline Python from the initial import commit)

## Legacy preview branch

Branch `preview-koko-hangul-v1` may still exist for historical reference. It is **not** wired to GitHub Pages; do not re-enable Actions-based deploys that target the live Pages environment from that branch.