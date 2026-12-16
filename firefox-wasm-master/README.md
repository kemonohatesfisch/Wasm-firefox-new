# Firefox in WebAssembly

This project compiles the Gecko engine to WebAssembly so that Firefox can be loaded inside another browser. This port is made possible by [emscripten](https://emscripten.org/) and the [WISP protocol](https://github.com/MercuryWorkshop/wisp-protocol) for networking support.

<img width="1920" height="1080" alt="ss-2026-07-15T16:17:54 137585236-04:00" src="https://github.com/user-attachments/assets/9fd4cc37-d76c-47a7-b31a-a8ddbbb37dc5" />

# BUILD INSTRUCTIONS
Must build on linux. Building on mac is not currently supported.

prequisites
- libpulse-dev
- node + pnpm

```bash
emsdk install 6.0.1
emsdk activate 6.0.1
rustup target add wasm32-unknown-emscripten
make web
```

# JIT
This project contains an attempt at a JS->WASM JIT. It is currently not usable on many websites. It can be toggled with the environment variable `GECKO_NOWASMJIT=1`


## Local profiles and persistence (modified demo)

The Chrome demo now prompts for a username and password before starting. The first
sign-in creates a local profile; later sign-ins open that profile. Each username maps
to its own Gecko profile directory in Origin Private File System (OPFS). Firefox
profile storage is where cookies, site data, history, preferences and the browser
cache are persisted by Gecko, so switching users switches those data sets as well.

**Important security limitation:** this is a local profile selector, not an online
account system. The password verifier is stored in this browser's local storage and
the profile contents are not encrypted by this change. Anyone with access to the
same browser origin and developer tools can bypass the prompt or inspect local data.
Use it as a convenience/privacy separation feature, not as protection for sensitive
information. Clearing site storage or using a different browser/device will not
synchronize profiles.

The demo also applies conservative iPhone/iPad startup settings (single style
thread, no experimental Wasm JIT, and a capped backing-store scale) to reduce memory
pressure. Performance still depends on the device and browser's WebAssembly/WebGL
support; this cannot make the Gecko Wasm build equivalent to native Firefox.
