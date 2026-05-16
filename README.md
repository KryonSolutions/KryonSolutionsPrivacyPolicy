# KryonSolutionsPrivacyPolicy

Static site hosting privacy policies and support pages for Kryon Solutions apps.
Served via **GitHub Pages** from this repository's default branch
(<https://kryonsolutions.github.io/KryonSolutionsPrivacyPolicy/>).

## Structure

```
.
├── index.html                  ← landing hub, lists all apps
├── apps.json                   ← central registry of apps (single source of truth)
├── assets/
│   └── styles.css              ← shared styling (light + dark mode)
└── apps/
    └── <slug>/
        ├── index.html          ← per-app mini-hub (Support + Privacy)
        ├── PrivacyPolicy.html  ← bilingual EN / RU
        └── Support.html        ← bilingual EN / RU
```

URLs:

| App | Hub | Privacy | Support |
|-----|-----|---------|---------|
| ColoringKeeper | `/apps/coloringkeeper/` | `/apps/coloringkeeper/PrivacyPolicy.html` | `/apps/coloringkeeper/Support.html` |

These are the URLs you paste into App Store Connect / Google Play Console.

## How to add a new app

1. Pick a slug (lowercase, hyphenated), e.g. `my-new-app`.
2. Copy the `apps/coloringkeeper/` folder to `apps/my-new-app/`.
3. Edit the three files inside:
   - **`index.html`** — change icon, title, tagline.
   - **`PrivacyPolicy.html`** — update sections 1–13. Be honest about what the new app actually does
     (data collected, permissions, third-party SDKs, network activity).
   - **`Support.html`** — rewrite the FAQs for the new app's features.
4. Append an entry to **`apps.json`** under `apps[]`.
5. Add a matching `<a class="link-card">` block to the root **`index.html`** (copy the existing
   ColoringKeeper block, change `href`, icon, title, description).
6. Commit, push. GitHub Pages will pick it up automatically (usually within a minute).

## Enabling GitHub Pages (one-time, if not done yet)

In the repository on github.com:

1. Settings → Pages.
2. **Source**: Deploy from a branch.
3. **Branch**: `main` (or whatever default is) / folder `/ (root)`.
4. Save. The site goes live at `https://kryonsolutions.github.io/KryonSolutionsPrivacyPolicy/`.

## Style notes

- All pages share `assets/styles.css`. Edit it once, every page updates.
- Light + dark mode are handled via `prefers-color-scheme`; nothing for the user to toggle.
- Pages are intentionally plain HTML — no build step, no framework, no JavaScript.

## Contact

`kryonsolutions@yandex.com`
