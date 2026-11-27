# Build on macOS

You need Node.js 22.23.4+, 24.22.1+, or 26.12.1+, Rust 1.90 or newer, and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/).

```bash
npm install
npm run tauri dev
```

The window uses a Vite server on port 1420.

This builds a release app and copies it to `/Applications`:

```bash
script/install-macos.sh
```

The built app is also at `src-tauri/target/release/bundle/macos/chess-app.app`. It is ad-hoc signed. The first open uses Control-click, then Open.
