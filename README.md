# APKRunner

A browser-local experimental APK player with a custom interface. Cloudflare Workers serves the launcher; the Android app executes in the browser through WineDroid's WebAssembly compatibility layer, not on the Worker or an Android server.

## Use

- Open the website, select or drop a single .apk file (up to 128 MB).
- Choose a screen resolution and click **Run APK**.
- Try the OpenCalc sample to check the runtime.
- Use mouse/touch and keyboard on the rendered screen; Reset ends the temporary session.

Your APK bytes are read with the browser's File API and written directly into the WebAssembly virtual filesystem. They are never sent to Cloudflare or any upload API. There is no public relay or internet proxy. The browser downloads the engine and optional sample from WineDroid's official asset hosts. APK files and session data are not persisted by the launcher.

## Important limitations

WineDroid is an early Android compatibility layer, not a full Android OS. The browser runtime interprets DEX and does not support Android native .so libraries, the desktop JIT, or Google Play Services. Some apps and games may crash or not run at all, especially native and 3D-heavy applications. Only use trusted, age-appropriate APK files you have permission to run. The first launch downloads approximately 15 MB of WebAssembly. Reloading loses the volatile session.

## Deploy

This repository is a single Cloudflare Worker without bindings, database, secrets, paid services, or build dependencies.

```sh
npx wrangler deploy
```

You can also paste worker.js into a new Cloudflare Worker. The live Worker can update separately from GitHub unless automatic builds are configured.

## Runtime provenance

The launcher uses the public browser runtime from [WineDroid](https://github.com/sohzm/winedroid) by Soham Bharambe (GPL-3.0-only, [license](https://github.com/sohzm/winedroid/blob/main/LICENSE)). It loads the upstream JavaScript using Subresource Integrity and the upstream WASM using an independently verified SHA-256 digest. The APKRunner interface is written for this project; it does not reproduce the upstream demo UI or bundle its runtime source or binaries. The engine's source and build instructions are available in the linked upstream repository. If the upstream JS or WASM changes, integrity checks will intentionally stop the launch until the pinned checksums are reviewed.

Sample: [OpenCalc](https://f-droid.org/packages/com.darkempire78.opencalculator/), downloaded only if selected from the WineDroid demo asset host and integrity-checked. APKRunner is not affiliated with Google, Android, or WineDroid.
