# Deploying **JupyterLite + VitePress** to GitHub Pages

The following notes derive from my efforts to deploy both a static website using VitePress and JupyterLite with a Pyodide kernel to GitHub pages in one repository. Because I already had a full VitePress website published at root when deciding to add JupyterLite, I decided to publish at `/jupyterlite/`. While it was very easy to make the JupyterLite interface show up under my sub-URL, integrating the Python functionalities was a struggle. JupyterLite needs a browser-capable Python kernel (**Pyodide** or **Xeus**). When trying to build this, I hit 403 errors because of CDN rate-limits. To avoid this in CI, I then tried to pre-download Pyodide files or run a search for available mirrors. This initially failed, too. 

---

## Repo Layout

```
.
├── docs/.vitepress/           # VitePress site (outputs to docs/.vitepress/dist)
├── jupyterlite/
│   ├── contents/              # Source files included in Lite build
│   │   └── notebooks/
│   │       └── your_notebook.ipynb
│   └── jupyterlite_config.json (optional)
└── .github/workflows/deploy.yml
```

---

## Workflow Essentials

### Triggers & Permissions

```yaml
on:
  push:
    branches: [ main ]
  workflow_dispatch:

permissions:
  contents: write
```

### Jobs (summary)

| Job                  | Purpose                          | Notes                               |
|----------------------|----------------------------------|-------------------------------------|
| `build-vitepress`    | Build VitePress static site      | Node 20, uploads `vitepress-dist`   |
| `build-jupyterlite`  | Build JupyterLite (Pyodide)      | Python ≥3.9 (use 3.11), uploads `jupyterlite-dist` |
| `assemble-and-deploy`| Merge into `dist/` and publish   | Push to `gh-pages` (or Pages Actions) |

---

## Toolchain (pin for JupyterLab 4 / Lite 0.6)

### Python deps (install in CI)

```bash
pip install   "jupyterlite-core>=0.6,<0.7"   "jupyterlite-pyodide-kernel>=0.6,<0.7"   "jupyter-server>=2.14,<3"   "jupyterlab_server>=2.27,<3"
```

---

## Pyodide: avoid 403s / rate-limits

### Pre-supply or mirror Pyodide at build time

- CI frequently gets **403 Forbidden** fetching `pyodide.js` from CDN.
- **Solutions (pick one):**
  1) **Pre-download** Pyodide assets into the repo or CI cache.
  2) **Probe mirrors** and set `JUPYTERLITE_PYODIDE_URL` to the first reachable URL.
  3) Maintain a small internal mirror for your org.

---

## Expected Output (after successful build)

```
dist/
├── index.html                 # VitePress site root
└── jupyterlite/
    ├── index.html             # JupyterLite entry
    ├── lab/   | retro/ | tree/  (any one is fine)
    └── pyodide/pyodide.js     # Python runtime (must exist)
```

---

## Quick CI Checklist

- [ ] Python ≥3.9 (CI uses 3.11)  
- [ ] Install: `jupyterlite-core`, `jupyterlite-pyodide-kernel`, `jupyter-server`, `jupyterlab_server`  
- [ ] Pre-supply or mirror **Pyodide** to avoid CDN 403s  
- [ ] Publish a unified `dist/` (add `.nojekyll`)  
- [ ] GitHub Pages source = **gh-pages / (root)** (for `peaceiris`)  
- [ ] Clear JupyterLite cache after deploy (once): *Settings → JupyterLite → Clear Storage*
