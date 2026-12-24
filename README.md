# Share Vault

Local encrypted vault for sharing subscription passwords with people you know — just send a URL.

- Slovak default, English toggle
- Amber tonal black-white design, IBM Plex, Sprout-style reactivity
- Master password (PBKDF2-SHA256 600k) + AES-GCM wrapped vault key; ciphertext only in localStorage
- Share links: encrypted package + key in URL fragment, 1h/24h/7d soft expiry (client-side; anyone with the link can open until expiry)
- Receiver can save to their own vault; who-has-what list for rotation
- Fingerprint unlock via WebAuthn PRF where available, auto-lock, haptics, encrypted backup export/import
- PWA: installable, offline shell via service worker

Serve the folder over HTTPS (e.g. GitHub Pages) and open `index.html`.
