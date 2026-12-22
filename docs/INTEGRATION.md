# Integrating On-Demand Fonts in React + TypeScript

This guide explains how a React + TypeScript web application (such as SA Chat)
can safely download, verify, cache, register, and apply optional font assets on
demand without bundling them in the main app build.

> [!NOTE]
> Only point your application at fonts whose licenses permit web
> redistribution. See [LICENSES/FONT_LICENSES.md](../LICENSES/FONT_LICENSES.md).

---

## Architecture Overview

1. User explicitly clicks **Download** / **Enable** for a font in Settings.
2. App fetches the font binary (prefer a version-pinned GitHub Release URL).
3. App computes the **SHA-256** digest via the Web Crypto API and compares it
   against the expected catalog checksum.
4. On match, the raw `ArrayBuffer` is persisted in **IndexedDB**.
5. The font is registered via the browser **`FontFace` API** and added to
   `document.fonts`.
6. CSS custom properties (`--font-text`, `--font-emoji`) update dynamically
   while preserving system fallback fonts.
7. User preferences are saved in `localStorage` so the app reloads the cached
   font offline on future visits.

---

## 1. Font Manifest Type

```ts
export type FontKind = 'text' | 'emoji';

export interface FontAsset {
  id: string;
  displayName: string;
  family: string;       // CSS font-family name registered with FontFace
  kind: FontKind;
  url: string;          // Version-pinned HTTPS URL
  sha256: string;       // Uppercase or lowercase hex digest
  sizeBytes: number;
}
```

---

## 2. SHA-256 Integrity Verification

```ts
export async function verifySha256(
  buffer: ArrayBuffer,
  expectedHex: string,
): Promise<boolean> {
  const hashBuffer = await crypto.subtle.digest('SHA-256', buffer);
  const actualHex = Array.from(new Uint8Array(hashBuffer))
    .map((b) => b.toString(16).padStart(2, '0'))
    .join('');

  return actualHex.toLowerCase() === expectedHex.toLowerCase();
}
```

If verification returns `false`, **discard the buffer immediately** and do not
cache or register it.

---

## 3. Storing Font Binaries in IndexedDB

```ts
const DB_NAME = 'sa-chat-fonts-db';
const DB_VERSION = 1;
const STORE_NAME = 'fonts';

interface StoredFont {
  id: string;
  family: string;
  kind: FontKind;
  sha256: string;
  buffer: ArrayBuffer;
  savedAt: number;
}

function openFontDb(): Promise<IDBDatabase> {
  return new Promise((resolve, reject) => {
    const req = indexedDB.open(DB_NAME, DB_VERSION);
    req.onupgradeneeded = () => {
      const db = req.result;
      if (!db.objectStoreNames.contains(STORE_NAME)) {
        db.createObjectStore(STORE_NAME, { keyPath: 'id' });
      }
    };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
}

export async function saveFont(entry: StoredFont): Promise<void> {
  const db = await openFontDb();
  return new Promise((resolve, reject) => {
    const tx = db.transaction(STORE_NAME, 'readwrite');
    tx.objectStore(STORE_NAME).put(entry);
    tx.oncomplete = () => resolve();
    tx.onerror = () => reject(tx.error);
  });
}

export async function loadFont(id: string): Promise<StoredFont | null> {
  const db = await openFontDb();
  return new Promise((resolve, reject) => {
    const tx = db.transaction(STORE_NAME, 'readonly');
    const req = tx.objectStore(STORE_NAME).get(id);
    req.onsuccess = () => resolve((req.result as StoredFont) ?? null);
    req.onerror = () => reject(req.error);
  });
}

export async function deleteFont(id: string): Promise<void> {
  const db = await openFontDb();
  return new Promise((resolve, reject) => {
    const tx = db.transaction(STORE_NAME, 'readwrite');
    tx.objectStore(STORE_NAME).delete(id);
    tx.oncomplete = () => resolve();
    tx.onerror = () => reject(tx.error);
  });
}
```

---

## 4. Downloading on Explicit User Action

Never download large font files automatically on page load. Trigger downloads
only inside an explicit user gesture handler, with abort/timeout support:

```ts
export async function downloadAndInstallFont(
  asset: FontAsset,
  signal?: AbortSignal,
): Promise<void> {
  const response = await fetch(asset.url, { signal, mode: 'cors' });
  if (!response.ok) {
    throw new Error(`Font download failed: HTTP ${response.status}`);
  }

  const buffer = await response.arrayBuffer();

  const valid = await verifySha256(buffer, asset.sha256);
  if (!valid) {
    throw new Error(`Integrity check failed for ${asset.displayName}`);
  }

  await registerFontFace(asset.family, buffer);

  await saveFont({
    id: asset.id,
    family: asset.family,
    kind: asset.kind,
    sha256: asset.sha256,
    buffer,
    savedAt: Date.now(),
  });
}
```

> **CORS Note:** GitHub raw URLs may restrict or redirect cross-origin browser
> `fetch()` requests depending on headers. For reliable production web delivery,
> verify CORS headers or host version-pinned Release assets behind a CDN you
> control (with `Access-Control-Allow-Origin`).

---

## 5. Registering Fonts with the `FontFace` API

```ts
export async function registerFontFace(
  family: string,
  buffer: ArrayBuffer,
): Promise<FontFace> {
  const face = new FontFace(family, buffer);
  const loaded = await face.load();
  document.fonts.add(loaded);
  return loaded;
}
```

---

## 6. Dynamic Application & System Fallback Preservation

Define CSS custom properties with safe system fallbacks so the app remains
legible if a font fails to load or is disabled:

```css
:root {
  --font-system-ui: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    "Helvetica Neue", Arial, sans-serif;
  --font-system-emoji: "Apple Color Emoji", "Segoe UI Emoji",
    "Noto Color Emoji", sans-serif;

  --font-text-active: var(--font-system-ui);
  --font-emoji-active: var(--font-system-emoji);
}

body {
  font-family: var(--font-text-active), var(--font-emoji-active);
}
```

Apply or reset dynamically:

```ts
export function applyFontFamily(kind: FontKind, family: string | null): void {
  const root = document.documentElement;
  if (kind === 'text') {
    root.style.setProperty(
      '--font-text-active',
      family ? `"${family}", var(--font-system-ui)` : 'var(--font-system-ui)',
    );
  } else {
    root.style.setProperty(
      '--font-emoji-active',
      family
        ? `"${family}", var(--font-system-emoji)`
        : 'var(--font-system-emoji)',
    );
  }
}
```

---

## 7. Persisting Preferences & Offline Availability

Store only lightweight IDs in `localStorage` (never binaries):

```ts
const PREFS_KEY = 'sa-chat-font-prefs';

export interface FontPrefs {
  textFontId: string | null;
  emojiFontId: string | null;
}

export function saveFontPrefs(prefs: FontPrefs): void {
  localStorage.setItem(PREFS_KEY, JSON.stringify(prefs));
}

export function loadFontPrefs(): FontPrefs {
  try {
    const raw = localStorage.getItem(PREFS_KEY);
    return raw ? JSON.parse(raw) : { textFontId: null, emojiFontId: null };
  } catch {
    return { textFontId: null, emojiFontId: null };
  }
}
```

On app startup, hydrate active fonts directly from IndexedDB — no network
request required, enabling full offline support:

```ts
export async function hydrateFontsOffline(): Promise<void> {
  const prefs = loadFontPrefs();

  for (const id of [prefs.textFontId, prefs.emojiFontId]) {
    if (!id) continue;
    try {
      const stored = await loadFont(id);
      if (!stored) continue;

      const valid = await verifySha256(stored.buffer, stored.sha256);
      if (!valid) {
        await deleteFont(id);
        continue;
      }

      await registerFontFace(stored.family, stored.buffer);
      applyFontFamily(stored.kind, stored.family);
    } catch (err) {
      console.warn(`Failed to restore cached font "${id}", using fallback.`, err);
    }
  }
}
```

---

## 8. Error Handling & Resilience Checklist

- **Network failure / offline during download:** Catch fetch errors, leave the
  currently active font untouched, and surface a retryable error message.
- **Checksum mismatch:** Reject and delete the payload; never register an
  unverified binary.
- **Corrupted IndexedDB entry:** Re-verify SHA-256 on startup; evict bad entries
  and revert silently to system fallback fonts.
- **Quota exceeded:** Catch `QuotaExceededError` when writing large emoji fonts
  (often 10–45 MiB) and prompt the user to free space.
- **`FontFace.load()` rejection:** Catch parse errors and keep system fallbacks
  active.
