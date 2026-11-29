<div align="center">

# EinMien

**Robotics Engineer · Embedded C Developer · Mechatronics M.Sc.**

*Big fan of flowers, trains, and all things that fly.*

<p>
  <img src="https://flagcdn.com/w20/lb.png" width="18" alt="Lebanon" /> Lebanese · 📍 Oradea, Romania
</p>

<p>
  <img src="https://img.shields.io/badge/Discord-einmien-0d1117?style=flat-square&logo=discord&logoColor=5865F2&labelColor=161b22" alt="Discord: einmien" />
</p>

</div>

---

### About Me

- **Education** — B.Sc. in Robotics · Currently pursuing an M.Sc. in **Advanced Mechatronic Systems**
- **Robotics & Leadership** — Member of **Team TOR (Team Oradea Robotics)** · **Technical Mentor & Head of IT** at **Robotics Club Oradea**
- **Embedded & Bare-Metal** — Low-level C/C++ firmware and bare-metal schedulers on RP2040 / RP2350 & AVR: dual-core designs, flash and USB drivers, sensor fusion (AHRS), LiDAR, and motor control
- **Backend & Automation** — Develop and run **JeremyBot**, a clustered anti-scam Discord moderation bot in Python, alongside telemetry and logging tools

---

### Highlights

- **MatchLog: a power-fail-safe, encrypted match recorder for competition robots** (RP2350). One core logs at 1 kHz and never blocks. The other bit-packs, encrypts (ChaCha20-Poly1305) and writes a flash ring, then exports each round to a USB stick or over Wi-Fi. **200 random power cuts, 0 failures, ≤ 140 ms lost per cut.**
- **JeremyBot: anti-scam moderation for Discord** (Python). Perceptual hashing and OCR catch scam images, GIFs and videos even when re-encoded or altered. It runs on a self-built 3-node cluster with zero-downtime rolling deploys, ~70 ms handovers and quorum-checked failover. Remote OCR workers cut a 40-image flood's p95 from 41 s to 11 s. Serves 6 servers (largest ~15k members), Discord-verified.
- **Found a silent multicore-safety bug in PlatformIO's Raspberry Pi platform, now fixed upstream.** `flash_safe_execute()` didn't pause the other core and `malloc` had no cross-core lock, so dual-core firmware froze or corrupted its heap within a second. Root-caused it and reproduced it on 4 boards (RP2040, RP2350A, RP2350B) in [platform-raspberrypi#128](https://github.com/maxgerhardt/platform-raspberrypi/issues/128); hardware-tested the maintainer's fix ([#131](https://github.com/maxgerhardt/platform-raspberrypi/pull/131), merged).
- **5× faster USB host writes** (59 → 313 KB/s) by patching Pico-PIO-USB to send bulk transfers back to back within a USB frame.
- **Maintainer of Team TOR's embedded library collection**: versioned releases, compatibility and hardware-resource records, CI build checks.



---

### Tech Stack & Hardware

<p align="center">
  <img src="https://img.shields.io/badge/C-0d1117?style=for-the-badge&logo=c&logoColor=A8B9CC" alt="C" />
  <img src="https://img.shields.io/badge/C++-0d1117?style=for-the-badge&logo=cplusplus&logoColor=00599C" alt="C++" />
  <img src="https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=3776AB" alt="Python" />
  <img src="https://img.shields.io/badge/PlatformIO-0d1117?style=for-the-badge&logo=platformio&logoColor=F5822A" alt="PlatformIO" />
  <img src="https://img.shields.io/badge/Pico_SDK-0d1117?style=for-the-badge&logo=raspberrypi&logoColor=A22846" alt="Pico SDK" />
  <img src="https://img.shields.io/badge/CMake-0d1117?style=for-the-badge&logo=cmake&logoColor=064F8C" alt="CMake" />
  <img src="https://img.shields.io/badge/RP2040_/_RP2350-0d1117?style=for-the-badge&logo=raspberrypi&logoColor=A22846" alt="RP2040 / RP2350" />
  <img src="https://img.shields.io/badge/AVR-0d1117?style=for-the-badge&logo=microchip&logoColor=ED1C24" alt="AVR" />
  <img src="https://img.shields.io/badge/Discord_Bots-0d1117?style=for-the-badge&logo=discord&logoColor=5865F2" alt="Discord Bots" />
  <img src="https://img.shields.io/badge/Git-0d1117?style=for-the-badge&logo=git&logoColor=F05032" alt="Git" />
</p>

---

### GitHub Stats

<p align="center">
  <a href="https://github-stats-extended.vercel.app/api?username=EinMien&include_all_commits=true&theme=dark_github">
    <img height="195" src="https://github-stats-extended.vercel.app/api?username=EinMien&include_all_commits=true&theme=dark_github" alt="GitHub Stats" />
  </a>
  <a href="https://github-stats-extended.vercel.app/api/top-langs?username=EinMien&langs_count=4&theme=dark_github">
    <img height="195" src="https://github-stats-extended.vercel.app/api/top-langs?username=EinMien&langs_count=4&theme=dark_github" alt="Top Languages" />
  </a>
</p>
