# Font Catalog

> [!WARNING]
> **Publication Status:** Neither font binary listed below is currently hosted
> or published in this repository because redistribution rights are restricted
> or unverified. See [LICENSES/FONT_LICENSES.md](../LICENSES/FONT_LICENSES.md)
> for the full metadata audit.

## Catalog Overview

| Font | Type | Filename | Download |
|---|---|---|---|
| SF Compact Rounded Thin | Text | `SF-Compact-Rounded-Thin.otf` | *Blocked — see licensing* (`https://github.com/OWNER/sa-chat-fonts/raw/refs/heads/main/fonts/text/SF-Compact-Rounded-Thin.otf`) |
| SA iOS 18 Emoji | Emoji | `iOS18.4.ttf` | *Blocked — see licensing* (`https://github.com/OWNER/sa-chat-fonts/raw/refs/heads/main/fonts/emoji/iOS18.4.ttf`) |

Replace `OWNER` with the actual GitHub username or organization **only after**
replacing the assets with legally redistributable fonts or obtaining written
redistribution authorization.

## Technical Details & Checksums

Calculated directly from the unmodified original source files in
`H:\SA Chat\src\assets\fonts\`.

### 1. SF Compact Rounded Thin

| Property | Value |
|---|---|
| **Display Name** | SF Compact Rounded Thin |
| **Category** | Normal Text Font |
| **Filename** | `SF-Compact-Rounded-Thin.otf` |
| **Target Repository Path** | `fonts/text/SF-Compact-Rounded-Thin.otf` |
| **File Size** | `6,319,660` bytes (`6.03 MiB`) |
| **SHA-256 Checksum** | `414D7D69B266D5ACAA778858EC62CBA13F88FD06BE2B3654E93296FEBB995D6F` |
| **Internal Family / Full Name** | `SF Compact Rounded` / `SF Compact Rounded Thin` |
| **Version** | `22.0d4e4` |
| **License Status** | **Prohibited** — Apple Inc. embedded license forbids redistribution and embedding |

### 2. SA iOS 18 Emoji

| Property | Value |
|---|---|
| **Display Name** | SA iOS 18 Emoji |
| **Category** | Emoji Font |
| **Filename** | `iOS18.4.ttf` |
| **Target Repository Path** | `fonts/emoji/iOS18.4.ttf` |
| **File Size** | `43,143,192` bytes (`41.14 MiB`) |
| **SHA-256 Checksum** | `5C16D962497CD1261481990D03CA2408EEA12F5D430B4E62802018A587AF93FD` |
| **Internal Family / Full Name** | `Apple Color Emoji` / `Apple Color Emoji` |
| **Version** | `2.019;GOOG;noto-emoji:20200307:BETA` |
| **License Status** | **Unverified / Restricted** — Copyright Apple Inc., no embedded license |

## Production Download URL Strategy

Once legally redistributable font assets are published:

- **Branch raw URL (mutable, useful for testing):**
  ```text
  https://github.com/OWNER/sa-chat-fonts/raw/refs/heads/main/fonts/text/<filename>
  https://github.com/OWNER/sa-chat-fonts/raw/refs/heads/main/fonts/emoji/<filename>
  ```
- **GitHub Release asset URL (recommended for production, immutable/version-pinned):**
  ```text
  https://github.com/OWNER/sa-chat-fonts/releases/download/v1.0.0/<filename>
  ```

Always verify the downloaded binary's SHA-256 digest before storing or loading
it in SA Chat. See [INTEGRATION.md](INTEGRATION.md).
