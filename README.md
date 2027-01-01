# Blood Browser for Android

An Android browser whose page renderer is the [blood-browser](https://github.com/context-dot-dev/blood-browser) engine (HTML parser, CSS cascade, font shaping, layout, paint, written from scratch in Blood). No Chromium, no WebView, no JavaScript.

**APK (release v1.0.0):** `BloodBrowser.apk`, 7,431,095 bytes, sha256 `f43a01c5cdea45588e1135400d4a5fcf37c084681ed11e3cde1062d2ae5c43b4`
- arm64-v8a, minSdk 28 (Android 9), targetSdk 36, signed (APK Signature Scheme v3), 16 KB page aligned.
- The APK binary is kept in the build workspace (`blood-browser-android/dist/BloodBrowser.apk`); upload it to this release with `gh release upload v1.0.0 dist/BloodBrowser.apk`.

## How it works

- `engine/` = upstream context-dot-dev/blood-browser at commit `2062016031d63b160daf79e408e7d304d8b4669d` (MIT) plus package `pkg/bloodandroid` (`render.blood`, `jni_bridge.c`, `package.blood`).
- `render.blood` parses HTML with the engine's `html` package, applies the UA sheet + page `<style>` sheets with `css.Engine`, lays out with `layout.run`, paints with `paint.render_with` (fonts: DejaVu Sans regular/bold) and reports bitmap, title and `<a href>` text-box rectangles to C through the `Sink` extern service. It exports `blood_render_page` and the eight `Java_com_bloodbrowser_app_BloodEngine_*` JNI entry points.
- `jni_bridge.c` implements the JNI methods for `com.bloodbrowser.app.BloodEngine`.
- `app/` is the thin Android shell (plain Java): toolbar with back/forward/reload/address/Go, progress bar, status line, scrollable page bitmap. Java fetches the page and linked stylesheets with `HttpURLConnection`, inlines the CSS, and asks Blood to render. Taps are hit-tested against the Blood link boxes. Error pages are rendered by Blood too.
- Build: Blood 0.0.21 toolchain, NDK r28 (clang 18), SDK platform 36, build-tools 36.0.0, JDK 21. `./build_apk.sh` builds the Blood cdylib for android-arm64, runs aapt2/javac/d8/zipalign -P 16/apksigner and verifies the result. `./fetch_engine.sh` reconstructs `engine/` from upstream and `overlay/`.

## Limits

- No JavaScript: script-built pages show only their static HTML.
- No images, web fonts, iframes, canvas, SVG images, media.
- Forms and buttons are not interactive; only links are tappable.
- Cached pages are not kept; no tabs, downloads, zoom or history UI.
- Long pages are capped at 12 M bitmap pixels (48 MB).
- Only the rendering subset of blood-browser is compiled (the full JS engine needs about 20 GB RAM to build).

## Tests

- `tests/UrlUtilTest.java`: address/escaping unit test on a JVM - passed.
- `tests/JniSmokeTest.java`: real `BloodEngine.java` on a host JVM against the host build of the same Blood package + JNI bridge; checks bitmap size, title, link rectangles, pixel colours and error paths - passed, also from worker threads.
- `tests/host_smoke.c` + `tests/fetch_prepare.py`: rendered live example.com, en.wikipedia.org (Web browser) and news.ycombinator.com with the Blood engine at 411 CSS px, 2.625x - passed; screenshots in `tests/out/` in the workspace project.
- APK checks: apksigner verify (v3, 1 signer), aapt2 badging (minSdk 28, targetSdk 36, arm64-v8a), zipalign -c -P 16, ELF LOAD align 0x4000, NEEDED only libc/libm/libdl, no TEXTREL, 8 JNI exports.
- Not tested: installation and launch on a device or emulator (no device; the build VM has no KVM).
