# PlayBridge for iPad — patched build

A Safari bookmarklet builder and setup guide for experimental Roblox Web Play.

## Changes in this build

- The default shared WebAssembly heap request is now 1 GB (`FIntWasmMemoryPages=16384`) instead of leaving Roblox's 2 GB request uncapped.
- The memory cap is installed inside `installJoinPatch`, which is serialized into the `em-pthread` Web Worker bootstrap. The previous implementation only wrapped `window.WebAssembly.Memory`; the actual WebClient heap is created in its worker, so the cap could miss the allocation most likely to pressure Safari.
- The cap preserves the requested minimum memory and caps only oversized shared-memory allocations. The old fallback that repeatedly tried arbitrary smaller allocations after an exception has been removed.
- The XHR response patch now also handles Safari implementations that expose `responseType="json"` as an object, in addition to text and ArrayBuffer responses.
- Fixed the FastFlag fetch rejection handler so it no longer retries with the catch callback's `arguments` (which are not the original fetch arguments).
- Bumped the local settings key so a previous saved 2 GB default does not silently override the new defaults.
- Updated the troubleshooting text to explain that lower memory limits may cause some large experiences to fail with an out-of-memory error.

## Important limitations

This is a best-effort mitigation, not proof that iPadOS will never terminate the tab. Safari/iPadOS may still kill a tab under memory pressure, and some Roblox experiences may require more than 1 GB. If a game reports an out-of-memory error, try 1.5 GB; if Safari still terminates the tab, try 768 MB or 512 MB. Higher caps can increase the risk of tab termination.

Bookmarklets cannot run at document-start. If the HUD reports **Hooked Late**, the WebClient worker or initial join request may already exist and cannot be retroactively patched; reload Web Play and tap the bookmarklet as soon as the page becomes available.

The project has not been validated on the user's physical iPad. Automated checks in this environment validate generated bookmarklet syntax, the worker-side memory-cap path, JSON XHR response patching, and the included route/page-hook unit tests. A full Vite production build could not be run because dependency installation timed out in this environment.

## Host

This is a Vite static site. On a machine with Node.js installed:

```sh
npm install
npm run build
```

Upload the generated `dist/` directory to any static host (for example Cloudflare Pages). The bookmarklet is generated in the browser by the app; after deploying, open the site on iPad Safari, copy the bookmarklet, and follow the iPad Setup section.
