# EndlessSkyFrame-Optimizer

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0f766e?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0284c7?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0369a1?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-9333ea?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

A lightweight companion for **Endless Sky** that leverages AI‑powered tuning and real‑time telemetry to squeeze every possible frame‑rate and smooth out gameplay on Windows PCs.

---

## 🚀 Quick Launch

1. **Download the latest release**
 ⬇️ [Releases · granitedeanuncover3/EndlessSkyFrame-Optimizer](https://github.com/granitedeanuncover3/EndlessSkyFrame-Optimizer/releases/latest)

2. **Run the installer** – it will add a “Launch Endless Sky” shortcut that automatically injects the optimizer.

3. **Start playing** – the tool will detect the game window, apply optimal settings, and open a small overlay with current FPS and GPU utilisation.

> *Tip:* The first run will generate a minimal config file in your `%APPDATA%\EndlessSkyFrame-Optimizer\`. You can tweak it later if needed.

---

## 📦 What It Does

- **AI‑based preset generation** – the optimiser samples your hardware and the current game state, then selects a performance profile that balances FPS, image quality, and CPU usage.
- **Hot‑reload** – adjust resolution, anti‑aliasing, or texture quality on the fly via the overlay; changes take effect immediately without restarting the game.
- **Telemetry dashboard** – live graph of FPS, GPU temperature, memory usage, and a simple “health” meter that warns if the game is under heavy load.
- **Preset library** – pre‑built profiles for common setups (1080p/1440p, 60 Hz/144 Hz monitors, low‑end GPUs) plus the ability to import/export your own.
- **Background optimisation** – automatically lowers background processes when the game is detected, freeing CPU cycles for the player.

---

## ⚙️ Configuration Basics

The optimizer stores settings in a plain JSON file (`config.json`). Only a handful of keys are exposed; the rest are auto‑generated.

```json
{
 "resolution": "1920x1080",
 "antialiasing": "4x",
 "texture_quality": "High",
 "auto_optimize": true
}
```

> *Changing a value* → the overlay will prompt you to apply the new setting. You can also use the command line:
> `EndlessSkyFrame-Optimizer.exe --set resolution 2560x1440`

---

## 📈 Performance Workflow

1. **Baseline Capture** – Launch the game with the optimizer and let it run for 5 minutes. It records FPS, GPU load, and CPU utilisation.
2. **Profile Generation** – The AI analyses the data and suggests a tuned preset.
3. **Validation Run** – Apply the preset and play a typical session; compare the new FPS to the baseline.
4. **Fine‑tuning** – If the FPS is still below your target, tweak the preset manually or let the AI run a second pass.

A small script `profile_test.bat` in the repo can automate steps 1‑3 on Windows.

---

## 🗺️ Roadmap Highlights

| Feature | Status | Notes |
|---------|--------|-------|
| Multi‑monitor support | ✔️ | Handles primary and secondary screens automatically |
| Linux compatibility | 🔜 | Porting planned for 2027 |
| Cloud sync for presets | 🔜 | Allows sharing across machines |
| In‑game voice chat integration | 🔜 | Will hook into Steam Overlay |

---

## ❓ FAQ

**Q:** *Does it modify the game files?*
**A:** No. The optimizer only adjusts launch parameters and in‑memory graphics settings.

**Q:** *Can I disable it during a multiplayer session?*
**A:** Yes. The overlay offers a quick “Pause” button that suspends all adjustments until you resume.

**Q:** *Will it work with custom mods?*
**A:** It respects the game’s mod list and will not interfere with mod‑managed settings. If a mod changes a graphic setting, the optimizer will defer to that value.

---

## 🔗 Related Topics

- endless-sky, frame-rate-optimizer, ai-performance, game-companion, pc-gaming, open-source, developer-tools, automation, system-monitor, windows-optimizer, presets-manager, launcher, endlessskyframe, optimizer, optimize

---

*EndlessSkyFrame-Optimizer – 2026*