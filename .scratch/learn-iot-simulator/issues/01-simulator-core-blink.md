# 01: Simulator core headless: Blink

**What to build:** Core simulator Kotlin (headless) memuat ESP32, Resistor, dan LED. Solver DC nodal berada di balik interface yang bisa diganti (ngspice nanti). Panggilan sketch `pinMode/digitalWrite/delay` menyalakan LED hanya bila Net-nya menyambung (LED A -> R -> pin ESP, LED K -> GND). Diuji lewat API core, bukan lewat UI.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] Rangkaian Blink yang benar membuat LED menyala/mati sesuai sketch pada waktu simulasi
- [ ] Memutus kabel atau salah pin membuat LED tidak menyala
- [ ] Solver berada di balik interface sehingga bisa ditukar tanpa mengubah pemanggil
- [ ] Tes memakai API publik core saja
