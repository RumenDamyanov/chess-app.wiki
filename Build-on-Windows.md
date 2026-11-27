# Build on Windows

You need Node.js 22.23.4+, 24.22.1+, or 26.12.1+, Rust 1.90 or newer, and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/).

```bash
npm install
npm run tauri dev
```

`npm run tauri build` writes the installer under `src-tauri/target/release/bundle/nsis/`.
