# 03: Runtime WASM di perangkat (wasm3/JNI)

**What to build:** WASM hasil kompilasi dijalankan di perangkat lewat wasm3 (JNI) terhadap API core, secara real-time. Blink end-to-end berjalan tanpa UI.

**Blocked by:** 01 (Simulator core headless: Blink), 02 (Compile backend (Ktor, stateless))

**Status:** ready-for-agent

- [ ] Sketch Blink terkompilasi berjalan di core dan LED berkedip pada waktu real-time
- [ ] Panggilan Arduino API dari WASM terhubung ke core
- [ ] Error runtime tidak membuat proses crash
