# 04: Aplikasi Android + UI pixel + workspace

**What to build:** Di HP, user menaruh ESP32, Resistor, LED, menarik Wire, menulis kode, menekan Run, dan LED berkedip. Seluruh UI pixel art dengan palet/sistem desain dari prototype (`prototype-ui-pixel`), workspace tak terbatas (pan/zoom), 16 px = 2,54 mm, ukuran part realistis. Aset baseline dibundel di APK. Pin hanya terlihat saat menyambung Wire.

**Blocked by:** 03 (Runtime WASM di perangkat (wasm3/JNI))

**Status:** ready-for-agent

- [ ] Alur place -> wire -> kode -> Run -> LED berkedip bekerja di Android
- [ ] Seluruh UI dan aset berupa pixel art
- [ ] Pan/zoom tanpa batas, part berukuran realistis
- [ ] Panel info part (apa itu, untuk apa, pin) dan komentar per part
- [ ] Aset baseline tersedia offline dari APK
