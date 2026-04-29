# Changes vs. upstream CNCKitchen/stlTexturizer

This fork tracks modifications made for embedding BumpMesh into the 3D.Tools
website. Below is a high-level list of files that differ from upstream.

## Added

- **`embed.css`** — full custom stylesheet applied on top of upstream `style.css`.
  Reskins buttons, sliders, checkboxes, sections, tooltips and the custom
  projection-type dropdown in the 3D.Tools soft-UI design system (neumorphic
  raised/inset shadows, rounded corners, accent color, press-down animation on
  click). Scoped under `.bumpmesh-host` so it doesn't bleed outside the embed.

- **`js/i18n/ru.js`** — Russian translations (185 keys). Added `'ru': { name:
  'Русский', keys: {...} }` entry to the language registry in `js/i18n.js`.
  Russian is selected by default on the 3D.Tools embedding.

- **`README-FORK.md`** — describes what this fork changed and why.
- **`CHANGES.md`** — this file.

## Modified

- **`style.css`** — all originally-global selectors were prefixed with
  `.bumpmesh-host` to prevent leaking into the embedding page's CSS. This
  includes base rules on `body`, `html`, `header`, `main`, `aside`, `section`,
  etc. A copy of the original is preserved as `style.original.css`.

- **`js/i18n.js`** — registers the `ru` language and wires the language picker.
  The small change is at the top of the registry block.

- **`js/presetTextures.js`** — texture preview paths changed from relative
  (`'textures/name.webp'`) to absolute (`'/texturizer-app/textures/name.webp'`)
  so they resolve correctly when BumpMesh is mounted under `/tool/stl-texturizer`
  on the embedding host.

- **`index.html`** — minor tweaks:
  - Attribute `data-label` added to `#reset-settings-btn` so the 3D.Tools wrapper
    can surface a visible "Сброс" caption next to the icon.
  - Tooltip-carrying elements use `data-tip` alongside `aria-label`; the wrapper
    reads `data-tip` for its own floating tooltip portal instead of relying on
    the native browser tooltip (which is clipped by ancestor `overflow:auto`).

- **`js/main.js`** — two small embedding hooks added; core algorithm code was
  not touched.
  - In `startExport(format)`: a `window.__bumpmeshQuotaCheck(format, snapshot)`
    hook is invoked before `handleExport` runs. The host site can implement
    daily-usage limits without modifying BumpMesh internals. If the hook returns
    `{ok: false}`, the export is cancelled. If the hook is undefined, throws,
    or returns `{ok: true}`, the export proceeds as upstream. The `snapshot`
    object contains `{format, stlName, textureName, settings}` for hashing the
    parameter set (used by 3D.Tools to deduplicate re-downloads of the same
    output configuration).
  - In `handleExport`, the output filename was simplified from
    `${stl}_${texture}_amp${amplitude}.stl` to `${stl}_textured.stl` because
    embedded users prefer a short readable name.

- **`js/previewMaterial.js`** — small embedding-related tweak (texture path
  resolution mirrors `presetTextures.js` change above).

## Not modified

None of the core algorithm files were touched:

- `js/displacement.js`
- `js/viewer.js`
- `js/maskingMesh.js`
- `js/threeWrapper.js` (and the imported three.js + fflate CDN modules)

These contain Stefan Hermann's original BumpMesh engine code and are kept 1:1
with upstream. The `js/main.js` modifications above are limited to two small
embedding hooks; the export pipeline, brush logic, geometry processing, and
all algorithmic code remain unchanged.

## Upstream commit

This fork is based on the upstream state as shipped to https://bumpmesh.com on
the date the initial import was made (see top-level git history once pushed).
Ideally future syncs with upstream happen by rebasing onto newer upstream
tags/commits.
