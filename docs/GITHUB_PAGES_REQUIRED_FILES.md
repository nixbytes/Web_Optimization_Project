# GitHub Pages Deployment Requirements

## Required Static Files for Hosting

This document explains exactly which files are needed to deploy the Web Optimization Project on GitHub Pages or any static hosting platform.

---

### ✅ Core Files (Deploy These Minimum)

Only these 6 files are strictly required:

```bash
index.html                              # Portfolio entry point
css/style.min.css                       # Global styles  
js/perfmatters.min.js                  # Performance scripts
views/pizza.html                        # Featured interactive demo
views/css/style.min.css                 # App-specific CSS
views/js/main.js + views/js/pizza.js    # Application logic (WASM bindings)
```

---

### 🎯 Complete File List in Repository

| Type | Files | Purpose | Location | Deploy? |
|------|-------|---------|----------|---------|
| HTML  | index.html, project-webperf.html, project-mobile.html, project-2048.html | Page content | Root `/` | ✅ (index required, others optional) |
| CSS   | css/style.min.css                | Global styling | `/css/`        | ✅ Yes |
| JS    | js/perfmatters.min.js            | Performance tools | `/js/`      | ✅ Yes |
| HTML  | views/pizza.html                 | Pizza app demo    | `/views/`   | ✅ Featured page |
| CSS   | views/css/style.min.css          | App-specific styles | `/views/css/` | ✅ Yes |
| JS    | views/js/main.js + pizza.js      | App logic         | `/views/js/`  | ✅ Yes (pizza.js required) |
| WASM  | views/js/pizza.wasm              | Compiled binary   | `/views/js/`  | ⚠️ Auto-loaded (no server needed) |

---

### ❌ NOT Needed for Static Deployment

These C source files and build artifacts are excluded:

```bash
src/pizza.c          ← Source code (compile-time only, never served)
src/server.c         ← HTTP server source (pure WASM deployment)
Makefile             ← Build automation (never used at runtime)
views/js/pizza.wasm  ← WASM binary (auto-loadable without HTTP server)
```

---

### 📦 Deployment Package Summary

**Standalone Static Site:**

```
/ (Repository Root - Deploy This Entire Folder)
├── index.html                             [✅ MAIN ENTRY]
├── css/
│   └── style.min.css                      [✅ GLOBAL STYLES]
├── js/
│   └── perfmatters.min.js                [✅ PERFORMANCE SCRIPTS]
├── views/
│   ├── pizza.html                         [✅ FEATURE Demo]
│   ├── css/
│   │   └── style.min.css                  [✅ APP STYLES]
│   └── js/
│       ├── main.js                        [✅ APP LOGIC]
│       └── pizza.js                       [✅ WASM BINDINGS]
```

---

### 🚀 Deployment Configuration

**GitHub Pages Settings:**

1. Navigate to **Settings → Pages tab** in your repository
2. Choose `gh-pages-docs` branch (or manually create it from root directory)
3. Root `/` deployment location selected
4. Save changes

**Git CLI Alternative:**

```bash
# Or push entire repo with gh-pages-docs set as deployment target:
git push -f origin gh-pages-docs
```

---

### 🌐 Available URLs After Deployment

Base URL for the entire site: `https://nixbytes.github.io/Web_Optimization_Project/`

| Access Path | Page Description |
|-------------|------------------|
| `/`         | Portfolio homepage (index.html) |
| `/project-webperf.html` | Web performance guide demo (optional feature page) |
| `/views/pizza.html` | Pizza generator application (featured interactive demo) |
| `/project-2048.html` | Classic tile-game showcase (optional feature) |

---

### ⚡ Performance Characteristics

**Static Site Stats:**

- **Total uncompressed size:** ~56KB (HTML files only)
- **Gzipped compression:** ~12.5KB total page assets
- **CSS loading:** 2 minified files (~1.5KB combined, already optimized)
- **JS execution:** No runtime dependencies required after initial load

All WebAssembly binaries load automatically through browser JavaScript (no server fetch needed).

---

**🎯 Branch Name Required: `gh-pages-docs`**

Git will use this branch name automatically for GitHub Pages deployments.
