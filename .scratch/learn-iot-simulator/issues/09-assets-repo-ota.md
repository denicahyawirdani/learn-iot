# 09: Repo aset terpisah + OTA

**What to build:** Repo publik `learn-iot-assets` berisi PNG pixel art + manifest + simbol skematik SVG. Rilis lewat GitHub Actions dengan `schemaVersion`. App mengunduh pembaruan aset, dengan baseline tetap di APK.

**Blocked by:** 04 (Aplikasi Android + UI pixel + workspace)

**Status:** ready-for-agent

- [ ] Rilis aset dihasilkan otomatis oleh GitHub Actions
- [ ] App mengunduh dan memakai aset baru bila schemaVersion kompatibel
- [ ] Tanpa jaringan, aset baseline tetap dipakai
- [ ] Aset dengan schemaVersion tidak kompatibel ditolak dengan aman
