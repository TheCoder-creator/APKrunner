# APKRunner

Two browser-local modes. The Cloudflare Worker serves code and public runtime assets; APKs execute in the browser.

## Full Android 17

Go to /android from the launcher. Start the phone, wait for the Android image and snapshot downloads, then use the runtime's APK installer. This mode runs LineageOS 24 (Android 17) on the ARM64 unkernel WebAssembly engine. It needs a modern browser with WebAssembly JSPI and WebGL2, at least 2 GiB guest memory (plus browser overhead), and substantial local storage and initial download time. The Android system image is 983 MB and phone snapshots vary between 264 and 292 MB.

**Offline only:** guest internet, Wisp, sharing and private-relay endpoints are disabled. An app store or game that requires online services may still be unusable. ARM64-only apps; no guarantee of compatibility. Use only trusted APKs you are authorized to run. The phone may save its state locally in browser storage.

### Full-mode provenance and delivery

The full Android mode uses the publicly released [wasmdroid v0.0.1](https://github.com/Aditya1404Sal/wasmdroid/releases/tag/v0.0.1), by Aditya Salunkhe, and [unkernel](https://github.com/pithings/unkernel), plus the bundled LineageOS components. The official release archive was verified against its published SHA-256. The Worker serves only byte ranges of named release files, verifies each extracted page asset against a pinned SHA-256, and streams large system image/snapshot responses. It preserves upstream licensing information at /licenses.md, disables the guest network backend in the JS build, and adds an APKRunner return link. It does not proxy arbitrary addresses or access the upstream private asset bucket.

Source: [wasmdroid](https://github.com/Aditya1404Sal/wasmdroid) (MIT), [Android port](https://github.com/Aditya1404Sal/wasmdroid/tree/main/unkernel) and component licenses in the upstream release. [Build/deploy documentation](https://github.com/Aditya1404Sal/wasmdroid#build-and-deploy-outline). The full-mode UI has APKRunner branding; upstream attribution, copyright, permission notices and source links are provided at /credits and /licenses.md.

## Lightweight mode (WineDroid)


- Open the website, select or drop a single .apk file (up to 128 MB).
- Choose a screen resolution and click **Run APK**.
- Try the OpenCalc sample to check the runtime.
- Use mouse/touch and keyboard on the rendered screen; Reset ends the temporary session.

Your APK bytes are read with the browser's File API and written directly into the WebAssembly virtual filesystem. They are never sent to Cloudflare or any upload API. There is no public relay or internet proxy. The browser downloads the engine and optional sample from WineDroid's official asset hosts. APK files and session data are not persisted by the launcher.

## Important limitations

WineDroid is an early Android compatibility layer, not a full Android OS. The browser runtime interprets DEX and does not support Android native .so libraries, the desktop JIT, or Google Play Services. Some apps and games may crash or not run at all, especially native and 3D-heavy applications. Only use trusted, age-appropriate APK files you have permission to run. The first launch downloads approximately 15 MB of WebAssembly. Reloading loses the volatile session.

## Deploy

This repository is a Cloudflare Worker with two JavaScript modules, without database bindings or secrets.

```sh
npx wrangler deploy
```

Deploy both modules together. The live Worker can update separately from GitHub unless automatic builds are configured.

## Runtime provenance

The lightweight launcher uses the public browser runtime from [WineDroid](https://github.com/sohzm/winedroid) by Soham Bharambe (GPL-3.0-only, [license](https://github.com/sohzm/winedroid/blob/main/LICENSE)). It loads the upstream JavaScript using Subresource Integrity and the upstream WASM using an independently verified SHA-256 digest. The APKRunner interface is written for this project; it does not reproduce the upstream demo UI or bundle its runtime source or binaries. The engine's source and build instructions are available in the linked upstream repository. If the upstream JS or WASM changes, integrity checks will intentionally stop the launch until the pinned checksums are reviewed.

Sample: [OpenCalc](https://f-droid.org/packages/com.darkempire78.opencalculator/), downloaded only if selected from the WineDroid demo asset host and integrity-checked. APKRunner is not affiliated with Google, Android, or WineDroid.
