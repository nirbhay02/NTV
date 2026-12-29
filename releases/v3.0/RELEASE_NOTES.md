# NTV Android TV — v3.0 Release Notes

**NTV v3.0** introduces login-free **CNCVerse (JiotvPlus)** live streaming, smart JioTV/CNCVerse auto-priority, in-player source switching, custom M3U playlists, Voice Boost, and a Sleep Timer.

---

## 🌟 What's New in v3.0

1. **Login-Free Live Channels (CNCVerse / JiotvPlus):**
   - Stream hundreds of Indian channels (Zee, Sony, Star, Colors, Sports, Kids, News) without requiring a JioTV login, with ClearKey JWK DRM and automatic token refresh.
2. **Smart Auto-Priority & Silent Failover:**
   - **Jio Logged-In:** Official JioTV server streams are Primary; CNCVerse acts as silent backup on failures or missing channels.
   - **Logged-Out:** CNCVerse + CloudFront act as Primary.
3. **In-Player Stream Source Switcher:**
   - Switch live between `Auto`, `JioTV`, and `CNCVerse` directly from the **Stream Settings** drawer (`►`).
4. **Custom M3U Playlists (Settings):**
   - Add or remove external `.m3u` / `.m3u8` playlist URLs in Settings without rebuilding the app.
5. **Clear Sound Voice Boost (+9 dB) & Sleep Timer:**
   - Toggle `Voice Boost (+9 dB)` (`LoudnessEnhancer`) and set an automatic Sleep Timer (`Off` / `30m` / `60m` / `90m`) from the player drawer.
6. **Seamless OTA Upgrade:**
   - Signed with the permanent release keystore (`app/release.keystore`, `versionCode: 15`) for direct in-app OTA updates from `v2.2.x`.

---

## 📦 APK Downloads

| Variant | Recommended For | File |
| :--- | :--- | :--- |
| **Universal APK** | Any Android TV, Google TV, Tablet, or Fire TV | [`NTV_v3.0.apk`](https://github.com/nirbhay02/NTV/releases/download/v3.0/NTV_v3.0.apk) |
| **ARM64 APK** | Modern 64-bit Android TVs & Tablets (Xiaomi Pad, Shield TV, Sony Bravia) | [`NTV_v3.0_arm64.apk`](https://github.com/nirbhay02/NTV/releases/download/v3.0/NTV_v3.0_arm64.apk) |
| **ARMv7 / Fire TV** | Amazon Fire TV Stick 4K / Lite, 32-bit Smart TVs | [`NTV_v3.0_firetv_armv7.apk`](https://github.com/nirbhay02/NTV/releases/download/v3.0/NTV_v3.0_firetv_armv7.apk) |
