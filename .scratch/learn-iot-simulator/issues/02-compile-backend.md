# 02: Compile backend (Ktor, stateless)

**What to build:** Backend Ktor tanpa database menerima sketch `.ino` dan mengembalikan WASM, atau error kompilasi yang terbaca (baris + pesan). Sketch Blink bisa dikompilasi. Kontrak HTTP didokumentasikan dan diuji.

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] POST sketch Blink valid mengembalikan WASM
- [ ] Sketch dengan syntax error mengembalikan error berisi baris dan pesan
- [ ] Backend tidak menyimpan state/DB
- [ ] Tes kontrak HTTP lulus
