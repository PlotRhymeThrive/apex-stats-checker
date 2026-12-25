<div align="center">

# Apex Stats Checker

**Track your real-time KD, win rate, and level progress without leaving the match.**

![Windows](https://img.shields.io/badge/OS-Windows-blue) ![Category](https://img.shields.io/badge/Type-Stats%20Overlay-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

</div>

You drop into Kings Canyon, fight hard, and lose. You check the lobby screen and wonder if that loss dropped your KD below 1.5 or pushed your win rate under 10%. Guessing kills your confidence. This tool puts your exact stats on screen while you play. No alt-tabbing. No guessing.

## 🚀 Quick start

1. Download the archive from the section at the bottom of this page.
2. Extract the folder to your desktop or a dedicated tools directory.
3. Close Apex Legends completely, then right-click `Install.exe` and select "Run as administrator".
4. Launch Apex, press `Insert` to toggle the overlay, and adjust your FOV in the settings menu.

No compiler needed. No driver installation required.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows flags unsigned executables. Click "More info" > "Run anyway" or add the extraction folder to your antivirus exclusions.
*   **VC++ Redistributable:** If the app refuses to start, install the latest Microsoft Visual C++ Redistributable (x64).
*   **Close Overlays:** Disable Discord, MSI Afterburner, and RivaTuner overlays to prevent hook conflicts.
*   **Display Mode:** Use Borderless Windowed mode in Apex settings if the overlay fails to appear in Fullscreen.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 📊 Real-time KD | Updates after every match end-screen, accurate to 2 decimal places. |
| 🏆 Win Rate % | Tracks lifetime wins against total games played, updated instantly. |
| 📈 Level Progress | Shows current level and XP bar progress toward the next level. |
| 🎯 Match Summary | Displays kills, damage, and placement for the last 5 matches. |
| 👤 Legend Stats | Breaks down performance by specific Legend played in the current session. |
| ⚙️ External Overlay | Runs outside the game process, zero memory injection or hooks. |
| 🔑 Hotkey Toggle | Press `Insert` to show/hide the panel in under 10 ms. |

## ⚙️ Settings that matter

*   **Update Interval:** Set to 30 seconds by default. Lower values (10s) increase API load; higher values (60s) delay stat updates.
*   **Opacity:** Start at 80%. Too high blocks vision; too low makes text unreadable in bright zones like World's Edge.
*   **Position Lock:** Drag the overlay to your top-right corner. Enable "Lock Position" to prevent accidental moves during intense fights.
*   **Data Source:** Defaults to public EA API. If rate-limited, switch to local cache mode which updates only on game restart.

## 🙋 Who it's for

*   **Grinders:** You need to know if one more win pushes you to Pred rank. See the exact number before you queue.
*   **Content Creators:** Display your stats live on stream without cluttering OBS with browser sources.
*   **Competitive Players:** Track consistency. If your KD drops 0.1 over ten games, you know your aim is off, not just bad luck.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 (64-bit) or Windows 11 |
| **Runtime** | .NET 6.0 Desktop Runtime |
| **Rights** | Admin rights recommended for overlay injection stability |
| **Anti-Cheat** | Works alongside Easy Anti-Cheat (EAC) as an external overlay |
| **Disk** | 50 MB free space |

> **Note:** Anti-cheat systems update frequently. This tool reads public data or uses external overlay methods. It does not modify game memory. Always test on an account you can afford to lose.

## 💡 Tips

*   **API Limits:** The EA API has strict rate limits. If stats stop updating, wait 5 minutes. Do not spam refresh.
*   **Private Profiles:** If your Apex profile is private, the tool cannot fetch data. Set your privacy settings to "Public" in-game.
*   **Damage Tracking:** Damage numbers are estimated based on kill feed and match history if direct API access is blocked. Kills are always exact.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This tool is an external overlay. It does not inject code into the game process or modify memory. However, any third-party software carries risk. Use at your own discretion.
</details>

<details>
<summary>Why does Defender flag it as a virus?</summary>
Unsigned executables often trigger false positives. The code is open for review in the source repository. Add the folder to your exclusions to stop the warnings.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes, for the overlay to render on top of Apex Legends reliably. Without admin rights, the window may hide behind the game client.
</details>

<details>
<summary>Does it survive a game update?</summary>
Since it does not hook into game memory, game updates rarely break it. Only EA API changes might affect data fetching.
</details>

<details>
<summary>Can I make my own profiles?</summary>
No, this tool tracks the currently logged-in EA account. It does not support multi-account switching without restarting the app.
</details>

<details>
<summary>Where are configs stored?</summary>
Settings are saved in `config.json` within the application folder. Edit it manually if the UI freezes.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| Nothing happens on hotkey | Run as Admin. Check if another app uses `Insert`. |
| Stats show 0 or null | Ensure your Apex profile is Public. Wait 2 minutes for API sync. |
| Overlay missing in-game | Switch Apex to Borderless Windowed. Disable conflicting overlays (Discord/RTSS). |

👉 **[Get the latest build](https://apex-stats.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Respawn Entertainment or Electronic Arts.

## 📥 Download

1. Get the latest build archive from the link below.
2. Extract it to a folder.
3. Run the executable.

