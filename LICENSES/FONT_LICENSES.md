# Font Licensing & Redistribution Verification

> [!CAUTION]
> **Redistribution Status: BLOCKED / NOT PERMITTED.**
> Neither font asset inspected for this repository may be publicly
> redistributed on GitHub at this time. Consequently, **no font binaries have
> been committed or published** to this repository.

This document records the exact licensing metadata extracted directly from the
OpenType/TrueType `name` tables of the original font files located in
`H:\SA Chat\src\assets\fonts\`. No licensing terms have been invented or
assumed.

---

## 1. SF Compact Rounded Thin (`SF-Compact-Rounded-Thin.otf`)

| Field | Value |
|---|---|
| **Display Name** | SF Compact Rounded Thin |
| **Filename** | `SF-Compact-Rounded-Thin.otf` |
| **Source Path** | `H:\SA Chat\src\assets\fonts\SF-Compact-Rounded-Thin.otf` |
| **File Size** | `6,319,660` bytes (`6.03 MiB`) |
| **SHA-256** | `414D7D69B266D5ACAA778858EC62CBA13F88FD06BE2B3654E93296FEBB995D6F` |
| **Copyright (name ID 0)** | `© 2015-2026 Apple Inc. All rights reserved.` |
| **Family / Subfamily** | `SF Compact Rounded` / `Thin` |
| **Full Name (name ID 4)** | `SF Compact Rounded Thin` |
| **Version (name ID 5)** | `Version 22.0d4e4` |
| **Unique ID (name ID 3)** | `SF Compact Rounded Thin; 22.0d4e4; 2026-05-27` |
| **PostScript Name (name ID 6)** | `SFCompactRounded-Thin` |
| **Trademark (name ID 7)** | `San Francisco is a trademark of Apple Inc.` |
| **Manufacturer / Designer** | `Apple Inc.` |
| **Vendor URL** | `http://www.apple.com/` |
| **Redistribution Permitted?** | **No — explicitly prohibited by embedded license** |

### Embedded License Excerpt (name ID 13)

The font file contains an embedded Apple San Francisco Compact Font license
agreement. Relevant verbatim excerpts:

> This San Francisco Compact Font (the “Apple Font”) is licensed to you by Apple
> Inc. (“Apple”) in consideration of your agreement to the following terms and
> the terms of the License Agreement for the Apple San Francisco Compact Font
> that was presented upon the downloading of the Apple Font. If you do not
> agree with these terms and the terms of the License Agreement for the Apple
> San Francisco Compact Font, do not use the Apple Font.
>
> You may use the Apple Font solely for creating mock-ups of user interfaces to
> be used in software products running on Apple’s iOS, iPadOS, macOS, tvOS or
> watchOS operating systems, as applicable.
>
> The grants set forth in this License do not permit you to, and you agree not
> to, install, use or run the Apple Font for the purpose of creating mock-ups of
> user interfaces to be used in software products running on any non-Apple
> operating system or to enable others to do so. **You may not embed the Apple
> Font in any software programs or other products. Except as expressly provided
> for herein, you may not use the Apple Font to, create, develop, display or
> otherwise distribute any documentation, artwork, website content or any other
> work product.**
>
> You may use the Apple Font: (i) only for the purposes described in this
> License and the License Agreement for the Apple San Francisco Compact Font;
> and (ii) only if you are a Registered Apple Developer, or as otherwise
> expressly permitted by Apple in writing.

### Verification Conclusion

**Redistribution is explicitly prohibited.** This font must **not** be uploaded,
redistributed, or embedded in a public repository or cross-platform web app
without written permission from Apple Inc.

---

## 2. SA iOS 18 Emoji (`iOS18.4.ttf`)

| Field | Value |
|---|---|
| **Display Name** | SA iOS 18 Emoji |
| **Filename** | `iOS18.4.ttf` |
| **Source Path** | `H:\SA Chat\src\assets\fonts\iOS18.4.ttf` |
| **File Size** | `43,143,192` bytes (`41.14 MiB`) |
| **SHA-256** | `5C16D962497CD1261481990D03CA2408EEA12F5D430B4E62802018A587AF93FD` |
| **Copyright (name ID 0)** | `Copyright Apple Inc.` |
| **Family / Subfamily** | `Apple Color Emoji` / `Regular` |
| **Full Name (name ID 4)** | `Apple Color Emoji` |
| **Version (name ID 5)** | `Version 2.019;GOOG;noto-emoji:20200307:BETA` |
| **Unique ID (name ID 3)** | `Apple Color Emoji` |
| **PostScript Name (name ID 6)** | `AppleColorEmoji` |
| **Embedded License (name ID 13)** | *None present* |
| **License URL (name ID 14)** | *None present* |
| **External License File Found** | *None found in SA Chat project* |
| **Redistribution Permitted?** | **No / Unverified — do not redistribute** |

### Verification Conclusion

The file identifies itself as **`Apple Color Emoji`** with copyright **`Copyright
Apple Inc.`** and contains **no embedded license text**. Its version string
(`Version 2.019;GOOG;noto-emoji:20200307:BETA`) also indicates a potentially
repackaged/modified build referencing Google Noto Emoji metadata alongside Apple
artwork. Because Apple Inc. does not license Apple Color Emoji for public
redistribution and no verified license grants redistribution rights, this font
must **not** be uploaded or redistributed in a public repository.

---

## Recommended Path Forward

If you need downloadable, publicly hosted fonts for SA Chat with unambiguous
redistribution rights, consider replacing them with open-source fonts licensed
under **SIL Open Font License 1.1 (OFL-1.1)**, **Apache License 2.0**, or
**CC-BY 4.0**, such as:

- **Rounded UI Text Fonts (OFL-1.1):**
  - `Inter` / `Nunito` / `Quicksand` / `M PLUS Rounded 1c`
- **Color Emoji Fonts:**
  - `Noto Color Emoji` (Apache 2.0 / OFL-1.1 — Google)
  - `Twemoji` (CC-BY 4.0 — graphics)

Always include the upstream license file verbatim inside `LICENSES/` when adding
any open-source font.
