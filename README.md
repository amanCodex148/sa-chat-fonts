# SA Chat Fonts

Official repository scaffolding and documentation for downloadable typography
and emoji font assets used by **SA Chat**.

> [!CAUTION]
> **Font Publication Blocked Pending Licensing Verification.**
> The two original font files inspected (`SF-Compact-Rounded-Thin.otf` and
> `iOS18.4.ttf`) are proprietary / unverified Apple Inc. assets whose
> redistribution rights **do not permit public hosting**. Accordingly, **no font
> binaries have been committed or published** to GitHub. See
> [LICENSES/FONT_LICENSES.md](LICENSES/FONT_LICENSES.md) for exact embedded
> metadata and licensing excerpts.

---

## Project Overview

This repository is designed to host independently maintained, versioned,
on-demand downloadable font assets for SA Chat so users can opt in to
additional typography and emoji packs without bloating the core application
bundle.

## Repository Structure

```text
sa-chat-fonts/
├── docs/
│   ├── FONT_CATALOG.md      # Catalog, sizes, SHA-256 digests, URL strategy
│   └── INTEGRATION.md       # React + TypeScript FontFace & IndexedDB guide
├── LICENSES/
│   └── FONT_LICENSES.md     # Verified embedded license metadata & blockers
├── .gitignore               # Blocks unverified font binaries & secrets
├── LICENSE                  # MIT license (documentation & examples only)
└── README.md
```

*(The `fonts/text/` and `fonts/emoji/` directories are intentionally omitted
from version control until legally redistributable fonts are selected.)*

## Font Catalog

| Font | Category | Filename | Size | SHA-256 | Redistribution Status |
|---|---|---|---|---|---|
| SF Compact Rounded Thin | Normal Text Font | `SF-Compact-Rounded-Thin.otf` | `6,319,660` bytes (`6.03 MiB`) | `414D7D69B266D5ACAA778858EC62CBA13F88FD06BE2B3654E93296FEBB995D6F` | **Blocked** — Apple embedded license prohibits redistribution & embedding |
| SA iOS 18 Emoji | Emoji Font | `iOS18.4.ttf` | `43,143,192` bytes (`41.14 MiB`) | `5C16D962497CD1261481990D03CA2408EEA12F5D430B4E62802018A587AF93FD` | **Blocked / Unverified** — Copyright Apple Inc., no embedded license |

See [docs/FONT_CATALOG.md](docs/FONT_CATALOG.md) for the full catalog table.

### Font Descriptions

- **SF Compact Rounded Thin (`SF-Compact-Rounded-Thin.otf`)**: Apple's San
  Francisco Compact Rounded Thin typeface (v22.0d4e4), intended as an optional
  normal UI/chat text font. Not licensed for public redistribution or embedding.
- **SA iOS 18 Emoji (`iOS18.4.ttf`)**: Color emoji font identifying internally
  as `Apple Color Emoji` (`Version 2.019;GOOG;noto-emoji:20200307:BETA`). No
  embedded license found; not cleared for public redistribution.

## Direct Download URLs (Placeholder — Not Yet Published)

Do **not** use these URLs in production until redistributable font assets have
been verified and published to GitHub:

**Normal Text Font**
```text
https://github.com/amanCodex148/sa-chat-fonts/raw/refs/heads/main/fonts/text/SF-Compact-Rounded-Thin.otf
```

**Emoji Font**
```text
https://github.com/amanCodex148/sa-chat-fonts/raw/refs/heads/main/fonts/emoji/iOS18.4.ttf
```

### Recommended Production Strategy: GitHub Release Assets

For production apps, pin downloads to immutable **GitHub Release** asset URLs
rather than branch `raw` URLs:

```text
https://github.com/amanCodex148/sa-chat-fonts/releases/download/v<MAJOR>.<MINOR>.<PATCH>/<filename>
```

## Installation & Usage

See [docs/INTEGRATION.md](docs/INTEGRATION.md) for a complete React +
TypeScript implementation covering:

- Explicit user-triggered downloading
- SHA-256 integrity verification via Web Crypto
- Caching font binaries in IndexedDB
- Registering fonts with the `FontFace` API
- Dynamic CSS custom property updates with system fallbacks
- Offline startup hydration and error handling

## Versioning Strategy

Once redistributable fonts are added, follow **Semantic Versioning** (`vMAJOR.MINOR.PATCH`):

- **MAJOR**: Replacing or removing an existing font family or breaking filename changes.
- **MINOR**: Adding new optional font assets or updated glyph releases.
- **PATCH**: Documentation updates, checksum fixes, or metadata corrections.

Publish each font bundle release as a tagged GitHub Release with SHA-256
checksums in the release notes.

## Licensing & Redistribution

- Original documentation and code examples in this repository are licensed under
  the [MIT License](LICENSE).
- Third-party font files are **never** covered by this repository's MIT License.
- Do **not** submit or commit any font file unless its redistribution license
  (e.g., SIL OFL 1.1, Apache 2.0, CC-BY 4.0) is verified and included verbatim
  in `LICENSES/`.

See [LICENSES/FONT_LICENSES.md](LICENSES/FONT_LICENSES.md) for full details.

## Contribution Guidelines

1. Never commit proprietary, unlicensed, or unverified font binaries.
2. Never commit credentials, API tokens, or secrets.
3. For any proposed open-source font addition, include:
   - Source URL and upstream license file in `LICENSES/`.
   - Exact file size and SHA-256 checksum in `docs/FONT_CATALOG.md`.
   - Entry in `README.md`.
4. Keep commits descriptive and scoped to a single change.
