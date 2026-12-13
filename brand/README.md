# Rusty Crab Labs Brand Assets & Guidelines

Brand guidelines and visual assets for **Rusty Crab Labs** (`rusty-crab-labs` / `rustycrablabs.dev`).

## Philosophy & Symbolism

The Rusty Crab Labs mark is built from two symmetrical geometric pincers interlocked around a sharp square core:

- **Upper Claw (Ember `#FB923C`):** Precision and clarity - sharp, deterministic tools without bloat.
- **Lower Claw (Rust `#EA580C`):** Systems-grade reliability and craft rooted in Rust and developer tooling.
- **Obsidian Core (`#0F1117`):** Minimalist engineering focus - low-noise, zero-egress security and DevEx software.

---

## Assets

| Preview | Asset | File | Description | Target Use |
| :-----: | :---- | :--- | :---------- | :--------- |
| <img src="./logo.svg" width="48" height="48" alt="Primary Logo" /> | **Primary Logo (SVG)** | [`brand/logo.svg`](./logo.svg) | Transparent-background vector pincer mark. | Headers, docs, README heroes (>= 28px). |
| <img src="./logo.png" width="48" height="48" alt="Primary Logo PNG" /> | **Primary Logo (PNG)** | [`brand/logo.png`](./logo.png) | Transparent 512x512 raster PNG mark. | Banners, slides, light/dark overlays. |
| <img src="./symbol.svg" width="48" height="48" alt="Symbol" /> | **Symbol / App Icon (SVG)** | [`brand/symbol.svg`](./symbol.svg) | Primary mark inside an obsidian tile (`#0F1117`). | Org avatar, vendor profile, social previews. |
| <img src="./symbol.png" width="48" height="48" alt="Symbol PNG" /> | **Symbol / App Icon (PNG)** | [`brand/symbol.png`](./symbol.png) | Rounded-tile 512x512 raster PNG icon. | App tiles and standalone dark badges. |
| <img src="./avatar.png" width="48" height="48" alt="Avatar PNG" /> | **Profile Avatar (PNG)** | [`brand/avatar.png`](./avatar.png) | Full-bleed `#0F1117` 512x512 square PNG. | GitHub org avatar, Atlassian Partner avatar. |
| <img src="./favicon.svg" width="32" height="32" alt="Favicon" /> | **Optical Favicon** | [`brand/favicon.svg`](./favicon.svg) | Pixel-tuned 32x32 favicon. | Browser tabs, bookmarks (`rustycrablabs.dev`). |

### Raw Embedding URLs

```markdown
<!-- Primary Mark -->
<img src="https://raw.githubusercontent.com/rusty-crab-labs/.github/main/brand/logo.svg" width="32" height="32" alt="Rusty Crab Labs" />

<!-- Obsidian Symbol -->
<img src="https://raw.githubusercontent.com/rusty-crab-labs/.github/main/brand/symbol.svg" width="64" height="64" alt="Rusty Crab Labs" />

<!-- Favicon -->
<link rel="icon" type="image/svg+xml" href="https://raw.githubusercontent.com/rusty-crab-labs/.github/main/brand/favicon.svg" />
```

---

## Color Palette

### Brand Accents

| Token | Hex | Role |
| :---- | :-- | :--- |
| **Ember** | `#FB923C` | Upper claw highlight, primary dark-mode warm accent |
| **Rust** | `#EA580C` | Lower claw base, primary light-mode warm accent |

### Dark Surfaces

| Token | Hex | Role |
| :---- | :-- | :--- |
| **Obsidian Canvas** | `#0F1117` | Page background and icon tile |
| **Obsidian Surface** | `#161B22` | Cards, navigation bars, tables |
| **Obsidian Elevated** | `#1C2128` | Code blocks, table headers, subtle controls |
| **Slate Border** | `#30363D` | Uniform borders and dividers |
| **Dark Text Primary** | `#E6EDF3` | Headings and primary copy |
| **Dark Text Muted** | `#8B949E` | Secondary labels and metadata |

### Light Surfaces

| Token | Hex | Role |
| :---- | :-- | :--- |
| **Alabaster Canvas** | `#F8FAFC` | Page background |
| **Paper Surface** | `#FFFFFF` | Cards, navigation bars, tables |
| **Fog Surface** | `#F1F5F9` | Code blocks, table headers, subtle controls |
| **Stone Border** | `#E2E8F0` | Uniform borders and dividers |
| **Light Text Primary** | `#0F172A` | Headings and primary copy |
| **Light Text Muted** | `#475569` | Secondary labels and metadata |
