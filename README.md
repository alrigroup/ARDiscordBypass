<p align="center">
  <img src="logo.png" alt="ARDiscordBypass Logo" width="180" />
</p>

# 🚀 ARDiscordBypass v3.5.0

<p align="center">
  <b>Native, process-isolated and safe solution to enable Screen Share (Go Live) and Camera on Discord in Brazil.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C%2B%2B20%20%7C%20Kotlin-blue.svg" alt="C++20 Kotlin">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20Android-E50914.svg" alt="Windows Linux Android">
  <img src="https://img.shields.io/badge/Version-3.5.0-brightgreen.svg" alt="Version 3.5.0">
  <img src="https://img.shields.io/badge/Tunnel-WireGuard%20Isolated-success.svg" alt="WireGuard Isolated">
  <img src="https://img.shields.io/badge/TOS-100%25%20Safe-orange.svg" alt="100% TOS Safe">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-ARGLFU%20v2-red.svg" alt="License ARGLFU v2"></a>
</p>

---

> **Company:** ALRI Group | **Division:** ALRI Development | **Team:** Core Infrastructure | **Lead:** @alexsanderalri | **License:** ARGLFU

## ⚡ What's New in Version 3.5.0

**Version 3.5.0** was completely rewritten in **native C++20** and **Kotlin**, replacing the old SOCKS5 system with a high-performance **WireGuard tunnel isolated per process (Per-App / Per-Process Split-Tunneling)**:

- 🔒 **Process Isolation**: Only Discord goes through the tunnel. Your browsers, games, downloads and the rest of the system keep their original internet connection with **0 ms of ping impact**.
- 🚀 **Single Standalone Executable**: On both Linux and Windows, the Proton generator engine ships **embedded as a binary object inside the executable**. Zero dependency on helper folders (`bin/`) or external DLLs — just download the `.exe` or Linux binary and run it! Extraction happens transparently and atomically into the user's local data folder (`%LOCALAPPDATA%\ARDiscordBypass` on Windows or `~/.local/share/ARDiscordBypass` on Linux).
- 🪟 **Safe Execution on Windows (`CreateProcessW` + WFP)**: Low-level native integration through the WFP driver and safe Win32 API calls (`CreateProcessW`) with dedicated anonymous pipes (replacing fragile `cmd.exe`/`_popen` shell calls), guaranteeing full support for passwords with special characters (`&`, `%`, `^`), clean process detachment and real-time progress streaming with no console windows flashing.
- 🐧 **Linux Network Namespaces (`netns`)**: Creation of an isolated namespace (`ar-discord-vpn`) in the Linux kernel, with no need to change your machine's global default route.
- 📱 **Native Android App**: Split-tunneling by package identifier (`com.discord`), an interface inspired by a retro-modern terminal with a 100% OLED Black background, a Quick Settings Tile in notifications and a notes Bottom Sheet.
- 🎨 **Responsive CLI with Animations**: Dynamic console-size detection, progressive construction of the ALRI logo in ASCII and asynchronous Braille spinners.
- 🖥️ **Optional GUI Edition (Dear ImGui + OpenGL)**: A new full graphical interface with the same design system as the Android app: native support for **Dark Mode (100% OLED Pure Black)** and **Light Mode** themes, the official ALRI logo rendered from the build, procedural vector icons (zero corrupted characters), fluid loading animations (spinning spinner, dynamic ellipsis, shimmer progress bar and pulsing status dot), a visual `.conf` selector, a Proton credentials manager and 0% CPU/GPU at rest.
- 🔑 **Session Persistence (Up to 1 Year)**: Once authenticated, the Curve25519 cryptographic certificate and the session are stored securely in `~/.protonvpn-session.json` (`%USERPROFILE%\.protonvpn-session.json`), allowing **instant 1-click** connections on subsequent runs.

---

## 🖥️ Two Editions Available: CLI vs GUI

**ARDiscordBypass** is built on a unified C++ core and distributed in two purpose-built editions:

| Feature | ⚡ CLI Edition (Ultra-light) | 🖥️ GUI Edition (Graphical Interface) |
| :--- | :---: | :---: |
| **Compiled Files** | `ARDiscordBypass_linux`<br>`ARDiscordBypass.exe` | `ARDiscordBypass_gui_linux`<br>`ARDiscordBypass_gui.exe` |
| **Binary Size** | ~13 MB (All-in-one) | ~14 MB (All-in-one with Dear ImGui) |
| **Portable Architecture** | **100% Single File (Standalone)**<br>*Embedded and self-extracting Proton generator* | **100% Single File (Standalone)**<br>*Embedded Proton generator and OpenGL logo* |
| **Visual Experience** | Animated TrueColor terminal (Braille dots) | Modern OLED Dark window (Dear ImGui) |
| **Ideal for** | Silent boot startup, shortcuts, scripts | Daily use, ping/IP monitoring and profile switching |
| **Controls** | Flags (`-stop`, `-cfg`, `-l`, `-h`) | Toggle button, native file picker and tabs |
| **Idle Consumption** | 0% CPU / 0% GPU | 0% CPU / 0% GPU (idle rendering suspension) |

---

## 📦 Downloads & Integrity Verification (Hashes & VirusTotal)

For full transparency and the safety of every user, we publish the public **VirusTotal** reports and the official **SHA-256** hashes of each compiled binary. You can verify the integrity of your file by running `sha256sum <file>` on Linux or `CertUtil -hashfile <file> SHA256` on Windows:

| Platform | Edition | File | VirusTotal Status | Official SHA-256 Hash |
| :--- | :---: | :--- | :---: | :--- |
| **Android** | Mobile | `ARDiscordBypass.apk` | [**0/75 Detections (100% Clean)**](https://www.virustotal.com/gui/file/3b4891d8e91de6689b1523c59e2aa8f291e8b40363c69efdb89a70668682db2c?nocache=1) | `3b4891d8e91de6689b1523c59e2aa8f291e8b40363c69efdb89a70668682db2c` |
| **Linux (x86_64)** | CLI | `ARDiscordBypass_linux` | [**0/75 Detections (100% Clean)**](https://www.virustotal.com/gui/file/c1675e9cbadda07ba2e7535981bd80e942bfd0c46796fcd35d980dd2860761f1?nocache=1) | `c1675e9cbadda07ba2e7535981bd80e942bfd0c46796fcd35d980dd2860761f1` |
| **Linux (x86_64)** | GUI | `ARDiscordBypass_gui_linux` | [**0/75 Detections (100% Clean)**](https://www.virustotal.com/gui/file/6e6cb8b1e5815ef4faefd02a5b75502fa85ca81e0b81d3c480e2949bf3bfea8e?nocache=1) | `6e6cb8b1e5815ef4faefd02a5b75502fa85ca81e0b81d3c480e2949bf3bfea8e` |
| **Windows (x64)** | CLI | `ARDiscordBypass.exe` | [**4/75 Detections (False Positive)**](https://www.virustotal.com/gui/file/df9983198147fb850b473ecd58f84fac72059eb9e75c54e31801c25ed1c7cecd?nocache=1) | `df9983198147fb850b473ecd58f84fac72059eb9e75c54e31801c25ed1c7cecd` |
| **Windows (x64)** | GUI | `ARDiscordBypass_gui.exe` | [**3/75 Detections (False Positive)**](https://www.virustotal.com/gui/file/0907e8d7e9ea1927fc6e5cfd35b59169d2cafe23f3a60832430031690e4468fa?nocache=1) | `0907e8d7e9ea1927fc6e5cfd35b59169d2cafe23f3a60832430031690e4468fa` |

> ℹ️ **Why do the Windows binaries show a few heuristic detections (False Positive)?**
> 
> The **ARDiscordBypass source code is 100% open and auditable**. This behavior on Windows is a **classic false positive from second-tier antivirus engines** for the following technical reasons:
> 1. **MinGW Static Linking (`-static`)**: So that you do not need to install DLLs or the Microsoft Visual C++ Redistributable, the binary embeds the standard C++ libraries directly inside the `.exe`, which some heuristic engines flag preemptively.
> 2. **Process and Network Manipulation (Win32 API)**: The executable uses operating-system APIs (`CreateProcessW` with `DETACHED_PROCESS` and network handle manipulation) to manage the split-tunneling tunnel and launch Discord in the background without leaking logs to the console. Generic antivirus tools often warn about new/unsigned programs that start other software.
> 3. **No Paid Commercial Certificate**: The executable is open source and has no commercial Code Signing certificate (which costs hundreds of dollars a year). The leading antivirus products on the market (Microsoft Defender, Kaspersky, Bitdefender, ESET, Sophos, Avast) recognize the binary as **100% safe and not malicious**.
> 4. **Independent Compilation**: If you wish, you can inspect the code in `PC/main.cpp` yourself and compile it with your own compiler by running `build.bat`!

---

## 🔑 How to Get Your Free WireGuard Connection (ProtonVPN)

To guarantee **maximum stability**, **zero connection drops** and **total privacy**, **ARDiscordBypass v3.5.0** does not use shared public keys (which cause collisions and packet blocks when multiple users try to stream at the same time). Instead, the application generates or uses a WireGuard tunnel exclusive to each user.

### 1. Create a Free ProtonVPN Account
> 💡 **IMPORTANT NOTICE: It is 100% FREE and you do NOT need to pay anything or register a credit card!**
> 
> ProtonVPN offers an official unlimited free plan. To create one:

1. Go to the official website: [**https://account.protonvpn.com/pt-br/login**](https://account.protonvpn.com/pt-br/login)
2. Select the **"Get Proton Free"** option (or "Continue with the free plan").
3. Create a username, enter your email and set a password.
4. Complete the free verification by email/code and your account will be active.

---

### 2. How to Use It in ARDiscordBypass

#### 💻 On the PC (Linux and Windows):
- **100% Single File and Portable (Single Standalone Executable)**: You do not need to download any `bin/` folder, helper file or DLL. The Proton engine and the graphical logo are **embedded directly inside the compiled executable**. Just double-click the `.exe` file (or run it on Linux) from any folder (e.g. Downloads or Desktop). On first run, the program itself self-extracts the Proton utility into the user's protected local data (`%LOCALAPPDATA%\ARDiscordBypass` on Windows or `~/.local/share/ARDiscordBypass` on Linux).
- **First Run**: When you open `./ARDiscordBypass_linux` or `ARDiscordBypass.exe` (or use the graphical interface), enter your **Username** (e.g. `user@proton.me` or `your_email@gmail.com`) and **Password** only once.
- **Full Automation via Win32 API / Linux Kernel**: The application performs the SRP handshake with the Proton API in the background (using native `CreateProcessW` with pipes on Windows and secure isolation on Linux, without opening extra CMD windows), selects the free international server with the lowest load and generates the exclusive WireGuard key profile `ardc_vpn.conf`.
- **Subsequent Runs**: The session and keys remain stored in `~/.protonvpn-session.json` (`%USERPROFILE%\.protonvpn-session.json` on Windows), valid for up to 1 year. Next time, the bypass connects **in a single instant click** without asking for credentials!
- **Automatic Dependency Installation (Linux)**: The application detects your distribution (`Arch`, `Ubuntu`, `Debian`, `Fedora`, `openSUSE`) and silently installs any missing essential utilities (`wireguard-tools`, `iproute2`, `iptables`, `curl`) without requiring manual commands.

#### 📱 On Android:
- The Android app has a modern **Category Tabs** system identical to the Desktop GUI version:
  - **DASHBOARD**: Real-time monitoring with a status Badge ("PROTECTED" / "DISCONNECTED"), `tun0` interface metrics, per-process isolated routing, latency (dynamic ping), a central 100% ALRI Red activation button and a shortcut to launch Discord directly.
  - **SETTINGS**: WireGuard profile management with an import button (`.conf`) and an exclusive **Total Configuration Cleanup** section to delete local profiles and reset data with 1 click.
  - **LOGS**: Retro-modern terminal console with auto-scroll and a log-clearing button.
  - **ABOUT**: Version information, ARGLFU v2 license, credits and shortcuts to the technical documentation and repository.

#### 🧹 How Does the Total Cleanup of Settings and Sessions Work?
If you want to delete the saved profile, remove login credentials or restore the application to its original factory state:
- **On the PC (GUI)**: Open the **SETTINGS** tab and click the **"CLEAR ALL SETTINGS AND SAVED DATA"** button. The application shuts down any active tunnel, deletes `ardc_vpn.conf` and erases the Proton session saved in `~/.protonvpn-session.json` (`%USERPROFILE%\.protonvpn-session.json` on Windows).
- **On the PC (CLI)**: Run the command `./ARDiscordBypass_linux -stop` and remove the local profile and session files.
- **On Android (APK)**: Open the **SETTINGS** tab and tap the **"CLEAR ALL SETTINGS AND DATA"** button. The application immediately disables the VPN, deletes the `ardc_vpn.conf` file from the app's private storage and clears the log buffer.

#### ⌨️ CLI Embedded in the GUI Version (Desktop):
The GUI version (`ARDiscordBypass_gui_linux` and `ARDiscordBypass_gui.exe`) **contains the fully embedded CLI**. If it is run with parameters from the terminal or CMD, it runs instantly in headless/console mode without opening the graphical interface:

| Parameter | Description |
| :--- | :--- |
| `(no arguments)` | Starts the modern Dear ImGui interface (or the CLI wizard if no graphical server is available). |
| `--cli` | Forces execution purely in command-line mode in the terminal. |
| `-stop`, `--stop` | **Full shutdown**: Closes every Discord instance, destroys the WireGuard tunnel and removes the isolated namespace / WireSock, returning the network to its original default state. |
| `-cfg <path>`, `--config` | **Custom configuration**: Points directly to any WireGuard `.conf` file on your disk without having to rename it. |
| `-l`, `--login`, `--proton` | **Credential renewal**: Forces a new login to the ProtonVPN API to generate updated keys and tunnel. |
| `-h`, `--help` | Displays the help menu with all available parameters. |

**Examples:**
```bash
# Undo the bypass and close everything:
./ARDiscordBypass_linux -stop

# Connect using your own .conf file:
./ARDiscordBypass_linux -cfg ~/Downloads/my_vpn.conf

# On Windows (Command Prompt or PowerShell):
ARDiscordBypass.exe -stop
ARDiscordBypass.exe -cfg "C:\Users\Name\Downloads\my_vpn.conf"
```

---

## 📊 Comparison: ARDiscordBypass vs Other Solutions

| Feature / Characteristic | Global VPN | Modified Client (Vencord/BetterDiscord) | Third-Party Sites (Web) | 🚀 **ARDiscordBypass v3.5.0** |
| :--- | :---: | :---: | :---: | :---: |
| **Impact on Game FPS** | 🔴 High FPS Drop | ⚠️ May cause a drop | 🔴 High (Browser RAM Usage) | 🟢 **ZERO (Isolated to Discord)** |
| **Native In-App Streaming** | ✅ Yes | ✅ Yes | ❌ No (Via Browser) | ✅ **Yes (100% Official)** |
| **Privacy of Your Screen** | ✅ Yes | ✅ Yes | 🔴 NO (Monitoring Risk) | 🟢 **100% Protected (P2P)** |
| **Account Safety (TOS)** | ✅ Safe | 🔴 **Permanent Ban Risk** | ⚠️ Questionable | 🟢 **100% Safe & Antiban** |
| **Latency (Ping) in Games** | 🔴 High Ping (+100 ms) | 🟢 Normal Ping | 🟢 Normal Ping | 🟢 **Native Ping (Untouched)** |
| **Manual Configuration** | 🔴 Requires heavy accounts and apps | ⚠️ Requires patching files | ⚠️ Requires logging into sites | 🟢 **Zero Configuration (1 Click)** |

---

## 📂 Repository Organization

```
ARDiscordBypass/
├── PC/
│   ├── main.cpp              ← C++20 entry point (responsiveness and animations)
│   ├── ui.h                  ← Terminal UI engine, Braille dots and TrueColor
│   ├── CMakeLists.txt        ← CMake for the Desktop module
│   ├── build.sh              ← Linux automation script (CLI + GUI)
│   ├── build.bat             ← Windows automation script (CLI + GUI)
│   ├── core/service.h        ← Desktop tunnel and process manager
│   ├── gui/                  ← Dear ImGui OpenGL graphical interface (Dark/Light)
│   └── os/
│       ├── linux/platform.h  ← Isolated WireGuard namespace (`ar-discord-vpn`)
│       └── windows/platform.h← WireSock WFP and Win32 process control
│
├── tools/
│   └── proton-confgen/       ← Open-source Proton profile generator (Go 1.22+)
│       ├── Makefile          ← Multi-platform build script
│       ├── cmd/protonvpn-wg/ ← CLI entry point (main.go with DNS fallback)
│       └── internal/         ← SRP auth, uTLS client, Proton API and WireGuard keygen
│
├── Mobile/
│   ├── Android/              ← Native Android app (Kotlin, VpnService, WireGuard GoBackend)
│   │   └── app/src/main/jniLibs/arm64-v8a/
│   │       └── libprotonconfgen.so ← Native binary generated from tools/proton-confgen
│   └── (iOS)/                ← Planned (NetworkExtension)
│
├── DOCS.md                   ← Full technical documentation and network engineering
├── README.md                 ← General project guide
├── ARDiscordBypass_linux     ← Compiled Linux CLI binary (~13 MB all-in-one)
├── ARDiscordBypass_gui_linux ← Linux Desktop GUI binary with Dear ImGui (~14 MB all-in-one)
├── ARDiscordBypass.exe       ← Compiled Windows CLI binary (~13 MB all-in-one)
├── ARDiscordBypass_gui.exe   ← Windows Desktop GUI binary with Dear ImGui (~14 MB all-in-one)
└── ARDiscordBypass.apk       ← Android app with category tabs (~16 MB)
```

---

## 🔓 Open-Source Transparency: About the `libprotonconfgen.so` Library

> ⚠️ **FULL TRANSPARENCY NOTICE: ARDiscordBypass has NO closed, proprietary library or opaque binary blob.**

Many projects claim to be open source but embed compiled binaries without providing the corresponding source code. At **ARDiscordBypass**, we value technical honesty and maximum integrity:

1. **Where is the source code for `libprotonconfgen.so`?**
   The complete source code is available in the **[`tools/proton-confgen/`](tools/proton-confgen/)** folder of this repository, written in **pure Go** and openly licensed.
2. **Why does the file end in `.so` and live in `jniLibs`?**
   On modern Android (Android 10+ / 14+), the operating system guidelines enforce **W^X** (*Write XOR Execute*) and **SELinux** policies:
   - Executing binaries extracted inside private folders (`/data/data/...`) without Root permission is forbidden (`EACCES: Permission denied`).
   - The only native and secure way recommended by the Android documentation to run a compiled support binary is to package it in the `jniLibs/<abi>/` folder with the system library naming convention (`lib*.so`) and `useLegacyPackaging = true`.
   - When the APK is installed, the Android operating system itself extracts the file into the protected library partition `/data/app/.../lib/arm64/` with **real execution permissions (`+x`)**, allowing the app to log in and generate the WireGuard profile securely and autonomously.
3. **How to rebuild the `.so` yourself from the Go code:**
   ```bash
   cd tools/proton-confgen
   CGO_ENABLED=0 GOOS=android GOARCH=arm64 go build -ldflags "-s -w" -o libprotonconfgen.so cmd/protonvpn-wg/main.go
   cp libprotonconfgen.so ../../Mobile/Android/app/src/main/jniLibs/arm64-v8a/libprotonconfgen.so
   ```
   Anyone can audit the Go code, recompile and verify the exact correspondence of instructions and network calls.

---

## 🛠️ How to Build

For detailed information about architecture, protocols and step-by-step manual compilation on every platform, see [**DOCS.md**](DOCS.md).

### Linux (Native)
```bash
cd PC
chmod +x build.sh
./build.sh
```

### Windows (MinGW / CMD)
Run `build.bat` inside the `PC/` folder for automated compilation with the embedded engine:
```cmd
cd PC
build.bat
:: Or to also build the GUI:
build.bat --gui
```
*(For detailed manual compilation via MinGW/GCC with `objcopy`, see Section 6.2 of [**DOCS.md**](DOCS.md).)*

### Android (APK & Go Engine)
```bash
# 1. (Optional) Rebuild the native Go Proton library:
cd tools/proton-confgen
CGO_ENABLED=0 GOOS=android GOARCH=arm64 go build -ldflags "-s -w" -o libprotonconfgen.so cmd/protonvpn-wg/main.go
cp libprotonconfgen.so ../../Mobile/Android/app/src/main/jniLibs/arm64-v8a/libprotonconfgen.so
cd ../..

# 2. Build the Android application with Gradle:
cd Mobile/Android
./gradlew assembleDebug
# Generates the file: app/build/outputs/apk/debug/app-debug.apk
```

---

## 🛡️ Security & Antiban

**ARDiscordBypass** operates in strict compliance with user safety:
- **Zero Injection**: There is no code injection, DLL hijacking or in-memory hooking.
- **Zero Modification**: No Discord file (`app.asar`, resources or installer) is modified.
- The bypass acts exclusively at the network transport layer, creating a dedicated route for Discord media packets through industry-standard encryption (ChaCha20-Poly1305).

---

## 🤝 Contributions

Contributions are welcome! Feel free to open an [Issue](https://github.com/alrigroup/ARDiscordBypass/issues) or submit a [Pull Request](https://github.com/alrigroup/ARDiscordBypass/pulls).

---

## 📄 License

This project is protected under the terms of the **ARGLFU (ALRI GROUP LICENSE FREE USE) Version 2 – 2026** license.

- 🟢 **Use and Distribution**: Free for personal, non-commercial use in its original form.
- 🔴 **Prohibition of Modification / Commercialization**: Selling, altering without authorization or commercially exploiting this code is forbidden.

See the [LICENSE](LICENSE) file for more information.

<br />

<p align="center">
  <b>ALRI GROUP</b> — <i>Technology & Software Architecture</i><br>
  Copyright © 2020-2026 ALRI Group. All rights reserved.
</p>
