# 📚 Technical Documentation — ARDiscordBypass v3.5.0

> **Systems Engineering, Architecture and Network Protocol Documentation**  
> **ALRI GROUP (ALRI Technology Ecosystem)** — Version 3.5.0 (2026)

---

## 📑 General Index

1. [System Overview & Architecture](#1-system-overview--architecture)
2. [Repository Structure](#2-repository-structure)
3. [PC Module (Desktop)](#3-pc-module-desktop)
   - [3.1 Linux — Network Namespace (`netns`) & WireGuard](#31-linux--network-namespace-netns--wireguard)
   - [3.2 Windows — Windows Filtering Platform (WFP) & Secure Execution (`CreateProcessW`)](#32-windows--windows-filtering-platform-wfp--secure-execution-createprocessw)
   - [3.3 Interface Layer & CLI UX (C++20)](#33-interface-layer--cli-ux-c20)
   - [3.4 Command-Line Parameters (CLI Parser)](#34-command-line-parameters-cli-parser)
   - [3.5 Graphical Edition (Dear ImGui + OpenGL)](#35-graphical-edition-dear-imgui--opengl)
   - [3.6 Self-Contained Single Binary Architecture (`Embedded Binary Auto-Extraction`)](#36-self-contained-single-binary-architecture-embedded-binary-auto-extraction)
   - [3.7 SRP Handshake, Credential Normalization & Error Mapping](#37-srp-handshake-credential-normalization--error-mapping)
4. [Mobile Module](#4-mobile-module)
   - [4.1 Android — VpnService with WireGuard GoBackend](#41-android--vpnservice-with-wireguard-gobackend)
   - [4.2 Split-Tunneling by Package Identifier](#42-split-tunneling-by-package-identifier)
   - [4.3 Quick Settings Tile & Asynchronous Updater](#43-quick-settings-tile--asynchronous-updater)
   - [4.4 In-App Proton Authentication via Native Library (`libprotonconfgen.so`) — 100% Open-Source](#44-in-app-proton-authentication-via-native-library-libprotonconfgenso--100-open-source)
   - [4.5 Future: iOS Engine (NetworkExtension)](#45-future-ios-engine-networkextension)
5. [Tunnel Infrastructure & Cryptography](#5-tunnel-infrastructure--cryptography)
6. [Compilation & Build Instructions](#6-compilation--build-instructions)
   - [6.1 Native Linux Build with CMake & Objcopy](#61-native-linux-build-with-cmake--objcopy)
   - [6.2 MinGW Cross-compile for Windows with Embedded Object](#62-mingw-cross-compile-for-windows-with-embedded-object)
   - [6.3 Android APK Build](#63-android-apk-build)
   - [6.4 Go Engine Compilation for Android (`libprotonconfgen.so`)](#64-go-engine-compilation-for-android-libprotonconfgenso)
7. [Security, Antiban and VirusTotal Reports](#7-security-antiban-and-virustotal-reports)
8. [License & Terms of Use](#8-license--terms-of-use)

---

## 1. System Overview & Architecture

**ARDiscordBypass v3.5.0** was designed to work around instabilities and infrastructure blocks affecting Discord RTC (WebRTC) media and screen/video broadcasts on Brazilian territory, without affecting the machine's global traffic and without requiring a full system VPN.

```
                              [ System Applications ]
                   WhatsApp / Browsers / Games / Steam / Spotify
                                          │
                                          ▼ (Direct Internet Connection)
                              ┌───────────────────────┐
                              │   Native WAN Interface │  (0 ms of extra latency)
                              └───────────────────────┘
                                          ▲
      [ Discord Desktop / Mobile ]        │
                   │                      │
                   ▼ (Selective Routing)  │
      ┌─────────────────────────┐         │
      │ ARDiscordBypass Engine  │─────────┘ (Strict Split-Tunneling)
      │  (WireGuard Isolated)   │
      └────────────┬────────────┘
                   │
                   ▼ (ChaCha20-Poly1305 Encrypted UDP Tunnel)
      ┌─────────────────────────┐
      │   WireGuard Server      │
      │   (Media Gateway)       │
      └─────────────────────────┘
```

---

## 2. Repository Structure

The project is structured into isolated platform domains with 100% open code:

```
ARDiscordBypass/
├── DOCS.md                     # This technical engineering documentation
├── README.md                   # Project presentation and user guide
├── LICENSE                     # ARGLFU v2 license terms
├── logo.png                    # Official ALRI visual identity
├── ARDiscordBypass_linux       # Linux x86_64 CLI executable (Single Standalone with embedded generator)
├── ARDiscordBypass_gui_linux   # Linux Desktop GUI executable with embedded CLI and Dear ImGui
├── ARDiscordBypass.exe         # Windows x64 CLI executable (Single Standalone with embedded generator)
├── ARDiscordBypass_gui.exe     # Windows Desktop GUI executable with embedded CLI and Dear ImGui
├── ARDiscordBypass.apk         # Compiled Android application
│
├── PC/                         # Native C++20 Desktop Solution
│   ├── CMakeLists.txt          # CMake configuration of the PC module (with objcopy embedding rules)
│   ├── build.sh                # Automated Linux build script
│   ├── build.bat               # Automated Windows build script
│   ├── main.cpp                # Entry point, verifier and CLI renderer
│   ├── ui.h                    # ANSI TrueColor palette, Braille spinners and responsiveness
│   ├── core/service.h          # Tunnel manager, multi-path resolution and processes
│   ├── bin/                    # Auxiliary binaries used in the build/link step
│   │   ├── proton-confgen      # x86_64 ELF binary for static linking on Linux
│   │   ├── proton-confgen.exe  # x64 PE binary for static linking on Windows
│   │   ├── wiresock-client.exe # WFP WireGuard injection client for Windows
│   │   └── ws_driver.sys       # WFP filtering kernel driver
│   ├── gui/                    # Dear ImGui OpenGL graphical interface (Dark/Light)
│   │   ├── app_window.cpp      # Main window, setup modals, notes and credits
│   │   ├── app_window.h        # GUI application header
│   │   ├── widgets.h           # Custom visual components
│   │   └── style.h             # ALRI Red color palette and themes
│   └── os/
│       ├── linux/platform.h    # Namespaces (`netns`), auto-extraction (~/.local/share) and WireGuard
│       └── windows/platform.h  # Native CreateProcessW, auto-extraction (%LOCALAPPDATA%) and WFP WireSock
│
├── tools/                      # Open-Source Auxiliary Tools
│   └── proton-confgen/         # Proton / SRP Engine Source Code (Go 1.22+)
│       ├── Makefile            # Multi-platform build automation
│       ├── cmd/protonvpn-wg/   # CLI entry point (main.go with DNS fallback)
│       ├── internal/auth/      # Official Proton SRP handshake and session renewal
│       ├── internal/api/       # HTTP/TLS transport with uTLS emulation
│       ├── internal/vpn/       # Discovery of free international servers
│       └── internal/wireguard/ # Curve25519 key generation and ardc_vpn.conf profile
│
└── Mobile/                     # Native Mobile Solutions
    └── Android/                # Android App (Kotlin, Jetpack, WireGuard GoBackend)
        ├── app/
        │   ├── build.gradle.kts
        │   └── src/main/
        │       ├── AndroidManifest.xml
        │       ├── jniLibs/arm64-v8a/
        │       │   └── libprotonconfgen.so         # Native binary compiled from tools/proton-confgen
        │       ├── java/com/alrigroup/ardcb/
        │       │   ├── MainActivity.kt             # Interactive OLED terminal, tabs and dialogs
        │       │   ├── service/DiscordVpnService.kt# Foreground VpnService
        │       │   ├── tunnel/WireGuardConfigManager.kt # Split-tunneling by UID
        │       │   ├── tunnel/ProtonAuthManager.kt # Native orchestrator of the Go generator
        │       │   ├── tile/BypassQuickTile.kt     # Quick Settings button
        │       │   └── updater/UpdateChecker.kt    # Asynchronous release validator
        │       └── res/                            # Terminal layouts, colors and themes
        ├── gradle/
        └── build.gradle.kts
```

---

## 3. PC Module (Desktop)

### 3.1 Linux — Network Namespace (`netns`) & WireGuard

On Linux, the standard VPN technique changes the machine's routing table (`ip route replace default`), affecting every open program. ARDiscordBypass uses the Linux kernel **Network Namespaces** feature (`ip netns`):

1. **Creation of the Isolated Namespace**:
   A namespace named `ar-discord-vpn` is created via `ip netns add ar-discord-vpn`.
2. **Virtual WireGuard Interface**:
   A `wg-ardc` interface is instantiated and moved into the namespace:
   ```bash
   ip link add wg-ardc type wireguard
   ip link set wg-ardc netns ar-discord-vpn
   ```
3. **Addressing and Dedicated Routing**:
   Inside the namespace, the private IP `10.7.0.2/24` is assigned and the default route is set to the WireGuard interface.
4. **Leak-Free Execution**:
   The Discord binary (native, Flatpak or Snap) is launched inside the namespace via:
   ```bash
   ip netns exec ar-discord-vpn sudo -u $REAL_USER env ... discord
   ```
   This way, **only Discord** and its Electron child processes travel through the tunnel; every other Linux software keeps connecting through the normal Ethernet/Wi-Fi.

### 3.2 Windows — Windows Filtering Platform (WFP) & Secure Execution (`CreateProcessW`)

On Windows, network namespaces do not exist in the same format as on Linux. The professional-grade solution is implemented through the **Windows Filtering Platform (WFP)** with the WireSock engine, managed by direct calls to the Win32 API:

1. **Kernel-Mode Filter (`ws_driver.sys`)**:
   WireSock intercepts packets at the transport layer (WFP) before they reach the Windows NDIS stack.
2. **Application Isolation Directive**:
   The dynamically generated configuration file defines:
   ```ini
   [Interface]
   PrivateKey = ...
   Address = 10.7.0.2/24
   DNS = 1.1.1.1
   #@ws:AllowedApps = Discord, DiscordCanary, DiscordPTB, Update
   ```
3. **Secure Subprocess Execution via the Win32 API (`CreateProcessW` vs `_popen`)**:
   - **Vulnerability of the Classic `_popen`**: The traditional `_popen` function forwards the command line to the batch interpreter `cmd.exe /c "..."`. `cmd.exe` has complex double-quote handling rules, stripping outer quotes when it detects multiple quoted arguments (breaking paths with spaces such as `C:\Program Files\...`). Additionally, special characters in strong passwords (such as `&`, `%`, `^`, `<`, `>`, `|`) are interpreted as redirection operators or environment variables by the shell, corrupting the SRP authentication.
   - **Robust Native Solution (`CreateProcessW` + Anonymous Pipes)**:
     ARDiscordBypass fully replaced shell calls with direct process invocation through `CreateProcessW`:
     - Arguments formatted with safe double-quote escaping.
     - Creation of unidirectional anonymous channels (`CreatePipe`) with the `bInheritHandle = TRUE` security attribute to capture `stdout` and `stderr`.
     - `CREATE_NO_WINDOW` flag, eliminating any unwanted flash of a black console window for the end user.
     - Non-blocking streaming reads via `ReadFile` (4 KB buffers), feeding the real-time progress callbacks of the graphical interface and the terminal.
4. **Handle Detachment and Console Cleanup**:
   The Discord and WireSock processes are instantiated with the `DETACHED_PROCESS` and `CREATE_BREAKAWAY_FROM_JOB` flags, redirecting residual handles to `NUL`. This prevents any leak of Electron logs into the bypass console.

### 3.3 Interface Layer & CLI UX (C++20)

- **Terminal Dimension Detection**: Performed via `ioctl(TIOCGWINSZ)` on Linux and `GetConsoleScreenBufferInfo` on Windows.
- **Adaptive Rendering**: Switches between the full ASCII art (for screens ≥ 80 columns) and the compacted art (for narrow terminals), preventing visual breaks.
- **Typing and Loading Animations**: The logo is built in layers with brightness pulse effects and the spinners operate asynchronously through `std::async` and `std::atomic<bool>`.

### 3.4 Command-Line Parameters (CLI Parser)

The `PC/main.cpp` entry point processes command-line arguments:

- `-stop`, `--stop`: Runs `stopBypass()`, sending termination signals to orphan processes (`ip netns pids`), killing Discord instances, destroying `wg-ardc` interfaces, removing the `ar-discord-vpn` namespace (or the WireSock service on Windows) and clearing singleton locks (`SingletonLock`, `SingletonCookie`, `SingletonSocket`).
- `-cfg <path>`, `--config <path>`: Allows pointing to any arbitrary WireGuard configuration file, skipping ProtonVPN automatic renewal and injecting the required interface and MTU directives.
- `-l`, `--login`, `--proton`: Forces interactive reauthentication via SRP with the `proton-confgen` utility.
- `-h`, `--help`: Displays the syntax specification and usage examples.

### 3.5 Graphical Edition (Dear ImGui + OpenGL)

The optional graphical variant (`PC/gui/`) provides a modern, reactive visual experience sharing the same Design System as the Android application:

- **Visual Unification (Light / Dark Mode identical to Android)**:
  - **Dark Mode**: 100% OLED Pure Black background (`#000000`), surface `#0A0A0A`, cards `#121212`, borders `#242424` and ALRI Red highlight (`#E50914`).
  - **Light Mode**: Light surface `#F8FAFC`, cards `#F1F5F9`, borders `#E2E8F0` and high-contrast typography `#0F172A`.
  - Instant toggle button in the header with procedural sun/moon icons.
- **Official Logo Embedded at Compile Time**:
  - The ALRI logo image (`logo.png`) is converted into a C binary array (`logo_data.h`) and compiled directly into the executable. Loading happens via `stb_image` into an in-memory OpenGL RGBA texture, making the executable 100% self-contained (independent of external files in the folder).
- **Procedural Vector Icons (Zero Corrupted `?` Glyphs)**:
  - Removal of the dependency on emojis from external UTF-8 fonts that caused question marks on Linux. The icons (Play, Stop, Sun, Moon, Check, Status) are drawn directly by the `ImDrawList` vector engine.
- **Fluid Loading & Status Animations**:
  - **Rotating Circular Spinner**: Smooth arc spinning at 60 FPS during asynchronous operations.
  - **Pulsing Status Dot**: Dynamic sine-wave ring on the active tunnel indicator.
  - **Indeterminate Progress Bar**: Shimmer effect with continuous transition.
  - **Retro Terminal with Blinking Cursor**: Log display in a monospace box with the `alri@ardcb:~$` prompt and a cursor blinking every 500 ms.
- **Rendering and Backends**:
  - On Linux: `GLFW 3` + `OpenGL 3` with idle event suspension (`glfwWaitEventsTimeout`), keeping CPU/GPU usage at 0% while at rest.
  - On Windows: pure Win32 (`imgui_impl_win32`) + `OpenGL 3`, producing a 100% static binary that requires no additional DLL.
- **Asynchrony & Responsiveness**: Tunnel initialization, negotiation and network tests run on dedicated threads (`std::async`), keeping the UI fluid and free of freezes ("Not Responding").
- **Native File Selector**: Integration with the operating system dialog boxes (`GetOpenFileNameW` on Windows and `zenity` / `kdialog` on Linux).

### 3.6 Self-Contained Single Binary Architecture (`Embedded Binary Auto-Extraction`)

In legacy versions and conventional split-tunneling tools, distribution required multiple loose files in relative folders (such as `bin/wiresock-client.exe`, `bin/proton-confgen.exe`, `.bat` scripts and support files). If the end user downloaded only the standalone executable into their `Downloads` folder or moved it to the Desktop, the program failed instantly because of broken relative paths.

**ARDiscordBypass v3.5.0** implements the **Single Standalone Executable** pattern:

1. **Raw Binary Object Linking (`objcopy`)**:
   During the compilation phase, the complete key-generation and Proton authentication utility is converted directly into a compilable object file:
   - **On Windows (PE-COFF x64)**:
     ```cmd
     objcopy -I binary -O pe-x86-64 -B i386:x86-64 proton-confgen.exe proton_confgen_embed.o
     ```
     Exports the global pointers:
     ```cpp
     extern "C" const char _binary_proton_confgen_exe_start[];
     extern "C" const char _binary_proton_confgen_exe_end[];
     ```
   - **On Linux (ELF x86_64)**:
     ```bash
     objcopy -I binary -O elf64-x86-64 -B i386:x86-64 \
       --rename-section .data=.rodata,alloc,load,readonly,data,contents \
       proton-confgen proton_confgen_embed.o
     ```
     Exports the global pointers:
     ```cpp
     extern "C" const char _binary_proton_confgen_start[];
     extern "C" const char _binary_proton_confgen_end[];
     ```
2. **Atomic Runtime Auto-Extraction (`ensureProtonConfgenAvailable`)**:
   On the first call of the service layer (`loginProton` or key verification):
   - The application locates the system's default application data folder:
     - **Windows**: `%LOCALAPPDATA%\ARDiscordBypass\proton-confgen.exe`
     - **Linux**: `~/.local/share/ARDiscordBypass/proton-confgen`
   - If the utility already exists and its size is intact (> 1 MB), extraction is skipped and execution proceeds immediately.
   - If it does not exist, the directory is created automatically (`CreateDirectoryW` / `mkdir -p`), the raw payload embedded in read-only memory (`.rodata`) is written to disk atomically and the proper execution permissions are assigned (`chmod 0755` on Linux).
3. **Operational Independence**:
   The user can place `ARDiscordBypass.exe` or `ARDiscordBypass_gui.exe` in any arbitrary directory, pen drive or shared folder without needing to install auxiliary folders or external configurators.

### 3.7 SRP Handshake, Credential Normalization & Error Mapping

Communication with the ProtonVPN identity servers follows the official **SRP (Secure Remote Password - RFC 5054)** cryptographic protocol, preventing the password from traveling in plain text. The authentication module was refined to guarantee resilience against common usage exceptions:

1. **Case-Insensitive Normalization of Usernames**:
   Users often fill in identifiers with different spellings or cases (`@Proton.me`, `@PM.ME`, `@protonmail.com`). The validation layer sanitizes and normalizes the identifier:
   ```go
   // Remove Proton suffixes ignoring upper and lower case
   cleanUsername := strings.TrimSpace(username)
   lower := strings.ToLower(cleanUsername)
   for _, suffix := range []string{"@proton.me", "@protonmail.com", "@pm.me"} {
       if strings.HasSuffix(lower, suffix) {
           cleanUsername = cleanUsername[:len(cleanUsername)-len(suffix)]
           break
       }
   }
   ```
   Emails from other providers (e.g. `@gmail.com`, `@outlook.com`) linked to the free Proton account are preserved in full.
2. **Humanized Handling of API Error Codes**:
   JSON error responses from the Proton API are intercepted and mapped to intuitive messages:
   - **Code `8002`**: *"Incorrect password. Check your Proton credentials."*
   - **Code `9001`**: *"User not found. Check your login or create a free Proton account."*
   - **Code `2001`**: *"Human verification required (reCAPTCHA) or account temporarily limited. Access account.protonvpn.com through your browser."*
   - **Timeout / DNS**: *"Proton API communication failure or timeout. Check your internet connection."*
3. **Multi-Path Profile Resolution & Yearly Persistence**:
   - The generated configuration file `ardc_vpn.conf` is automatically synchronized between the current working folder and the execution directory.
   - The SRP session token is written to `~/.protonvpn-session.json` (`%USERPROFILE%\.protonvpn-session.json`), with restricted permissions and validity of up to 1 year (e.g. 2027), eliminating the need to retype credentials on every startup.

---

## 4. Mobile Module

### 4.1 Android — VpnService with WireGuard GoBackend

The Android application uses the official WireGuard library integrated in Go (`com.wireguard.android:tunnel:1.0.20230427`), running under Android's `VpnService` API:

```kotlin
val intent = VpnService.prepare(context)
if (intent == null) {
    // Permission already granted by the user
    startVpnServiceInternal()
}
```

### 4.2 Split-Tunneling by Package Identifier

To avoid consuming the user's mobile data and to avoid affecting banks, WhatsApp or streaming:
```kotlin
val builder = VpnService.Builder()
val targetPackages = listOf(
    "com.discord",
    "com.discord.canary",
    "com.discord.ptb",
    "com.aliucord",
    "com.vencord"
)
for (pkg in targetPackages) {
    try {
        builder.addAllowedApplication(pkg)
    } catch (ignored: PackageManager.NameNotFoundException) { }
}
```
Only traffic originating from these UIDs is captured by the `tun0` interface.

### 4.3 Quick Settings Tile & Asynchronous Updater

- **Quick Settings Tile**: Users on Android 7.0+ can add the ARDiscordBypass quick button to the notification center, turning the tunnel on or off with a single tap without opening the interface.
- **UpdateChecker**: Asynchronous validation against the GitHub Releases REST API (`https://api.github.com/repos/alrigroup/ARDiscordBypass/releases/latest`), notifying the user without blocking the UI thread.

### 4.4 In-App Proton Authentication via Native Library (`libprotonconfgen.so`) — 100% Open-Source

The Android application embeds the native engine `libprotonconfgen.so` packaged in `Mobile/Android/app/src/main/jniLibs/arm64-v8a/`.

#### 🔍 Source Code Transparency and Origin
- **100% Open and Local Code**: This file is **NOT** a proprietary third-party binary library nor closed-source code. Its source code resides entirely in the **`tools/proton-confgen/`** folder of this same repository and is licensed as free software.
- **Entry Point**: Implemented in Go 1.22+ in `tools/proton-confgen/cmd/protonvpn-wg/main.go`.
- **Cryptography & API Modules**:
  - `internal/auth/`: Implementation of the SRP protocol (*Secure Remote Password*, RFC 5054) with local generation of ephemeral secrets and SHA-512 hash computation.
  - `internal/api/`: HTTPS transport with the uTLS library to avoid WAF/Cloudflare blocks on Proton gateways.
  - `internal/vpn/`: Asynchronous discovery of the Proton node list with selection of low-load free servers.
  - `internal/wireguard/`: Generation of Curve25519 asymmetric key pairs (ECDH) and structuring of the `ardc_vpn.conf` profile file.

#### 🛡️ Why is the file named `.so` and placed in `jniLibs`? (W^X Restrictions on Android)
From Android 10 (API 29) onward, Google introduced strict security policies in the Linux kernel called **W^X** (*Write XOR Execute*) combined with **SELinux** restrictions:
1. **Blocking of Executables in Private Storage**: If an ordinary executable binary is copied or extracted to `/data/data/<package>/` or `/data/user/0/<package>/files/`, any attempt to invoke it via `ProcessBuilder` or `Runtime.getRuntime().exec()` fails immediately with the system error:
   ```
   java.io.IOException: Cannot run program: error=13, Permission denied (EACCES)
   ```
   Even if the application performs native `chmod 755` calls, SELinux blocks `execve()` and `mmap(PROT_EXEC)` system calls on partitions mounted with the `noexec` flag.
2. **The Canonical Solution Approved by Android**: The only legitimate way on modern Android systems (without requiring Root privileges) to execute compiled support code from native code (C/C++/Go/Rust) is to package it in the `jniLibs/<abi>/` directory with the standard shared library naming convention:
   ```
   lib<module_name>.so
   ```
3. **Operating System Installation Mechanism**:
   With the `useLegacyPackaging = true` directive in `build.gradle.kts` (equivalent to `android:extractNativeLibs="true"` in the Manifest), the Android system package installer itself (`PackageManagerService`) extracts the file during installation into the system folder:
   ```
   /data/app/~~.../com.alrigroup.ardcb-.../lib/arm64/libprotonconfgen.so
   ```
   This folder is mounted by the Android kernel with legitimate execution attributes (`PROT_EXEC` / `+x`), allowing `ProtonAuthManager.kt` to run the generator binary directly at runtime via `ProcessBuilder`.

#### 🌐 Custom DNS Fallback for Pure Go on Android
In the Android ecosystem, compiling in pure Go without CGO (`CGO_ENABLED=0`) caused a DNS resolution failure (`lookup api.protonvpn.ch: no such host` or `failed to get auth info`), because pure Go tries to read the `/etc/resolv.conf` file, which **does not exist** in the Android file system (where DNS is managed by the `netd` daemon).

To work around this in a 100% reliable way, the source code in `tools/proton-confgen/cmd/protonvpn-wg/main.go` injects directly into runtime initialization a custom resolver with fallback to public DNS servers over UDP:
```go
func init() {
	net.DefaultResolver = &net.Resolver{
		PreferGo: true,
		Dial: func(ctx context.Context, network, address string) (net.Conn, error) {
			var d net.Dialer
			conn, err := d.DialContext(ctx, "udp", "1.1.1.1:53")
			if err != nil {
				return d.DialContext(ctx, "udp", "8.8.8.8:53")
			}
			return conn, nil
		},
	}
}
```

### 4.5 Future: iOS Engine (NetworkExtension)

The `Mobile/` folder structure was designed to host the Swift/Xcode project using `NETunnelProvider` with the WireGuardKit engine for iOS.

---

## 5. Tunnel Infrastructure & Cryptography

| Parameter | Value / Specification |
| :--- | :--- |
| **Protocol** | WireGuard (UDP) |
| **Symmetric Encryption** | ChaCha20 with Poly1305 authentication (RFC 7539) |
| **Key Exchange** | Curve25519 (ECDH) with exclusive key pairs |
| **Hash Function** | BLAKE2s |
| **Gateway Endpoint** | Dynamic (ProtonVPN US/NL/JP) or defined in `ardc_vpn.conf` |
| **MTU** | 1280 (Guarantees passage without fragmentation) with TCP MSS Clamping |
| **Keepalive** | 25 seconds |
| **Session Authentication** | Local tokens in `~/.protonvpn-session.json` (permission `0600`) |

The system does not use global keys or credentials embedded in the code, mitigating the risks of packet collisions, traffic saturation and infrastructure blocks. Each user generates their own free international tunnel through the ProtonVPN API or uses their personal WireGuard configuration.

---

## 6. Compilation & Build Instructions

### 6.1 Native Linux Build with CMake & Objcopy

Requirements: GCC 11+ or Clang 13+ with C++20 support, CMake 3.16+, binutils (`objcopy`), and optionally `libglfw3` (`libglfw3-dev` on Ubuntu/Debian, `glfw` on Arch) and OpenGL if you compile the graphical interface.

The `build.sh` script and `CMakeLists.txt` automatically handle converting the `bin/proton-confgen` binary into an embedded ELF object (`proton_confgen_embed.o`) and linking it directly into the final executables:

**Default Mode (Ultra-light CLI only):**
```bash
cd PC
chmod +x build.sh
./build.sh
# Produces: ../ARDiscordBypass_linux (~13 MB with 100% embedded Proton engine)
```

**Full Mode (CLI + GUI together):**
```bash
cd PC
./build.sh --gui
# Produces:
#   ../ARDiscordBypass_linux      (~13 MB - Single Executable CLI)
#   ../ARDiscordBypass_gui_linux  (~14 MB - Single Executable GUI Dear ImGui)
```

Or manually through CMake:
```bash
cd PC
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_GUI=ON
cmake --build build --parallel
```

### 6.2 MinGW Cross-compile for Windows with Embedded Object

On Linux (with `mingw-w64` installed) or on native Windows (via `build.bat`):

**Step 1: Convert the Go utility into an x64 PE-COFF Object:**
```bash
cd PC/bin
x86_64-w64-mingw32-objcopy -I binary -O pe-x86-64 -B i386:x86-64 proton-confgen.exe ../proton_confgen_embed.o
cd ..
```

**Step 2: Compile the CLI (`ARDiscordBypass.exe`):**
```bash
x86_64-w64-mingw32-g++ -std=c++20 -O3 \
  -static -static-libgcc -static-libstdc++ \
  -I. main.cpp proton_confgen_embed.o \
  -o ../ARDiscordBypass.exe \
  -lws2_32 -lwinhttp
x86_64-w64-mingw32-strip ../ARDiscordBypass.exe
```

**Step 3: Compile the GUI (`ARDiscordBypass_gui.exe`):**
```bash
x86_64-w64-mingw32-g++ -std=c++20 -O3 \
  -static -static-libgcc -static-libstdc++ \
  gui/main.cpp gui/app_window.cpp \
  proton_confgen_embed.o \
  gui/vendor/imgui/*.cpp \
  gui/vendor/imgui/backends/imgui_impl_win32.cpp \
  gui/vendor/imgui/backends/imgui_impl_opengl3.cpp \
  -I . -I gui -I gui/vendor/imgui \
  -lopengl32 -lgdi32 -luser32 -lcomdlg32 -lshell32 -ldwmapi -limm32 -lws2_32 -lwinhttp \
  -mwindows -o ../ARDiscordBypass_gui.exe
x86_64-w64-mingw32-strip ../ARDiscordBypass_gui.exe
```

*(On Windows, you can simply open the Command Prompt in the `PC` folder and run `build.bat` or `build.bat --gui` to compile everything automatically).*

### 6.3 Android APK Build

Requirements: JDK 17 and the Android SDK with Platform-Tools.

```bash
cd Mobile/Android
./gradlew assembleDebug
# The APK will be generated at app/build/outputs/apk/debug/app-debug.apk
```

To install directly via ADB:
```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### 6.4 Go Engine Compilation for Android (`libprotonconfgen.so`)

Requirements: Go 1.22+ installed on the operating system.

To audit or recompile the native Proton generator binary used by the Android APK from the source code:

```bash
# 1. Enter the folder with the open Go code
cd tools/proton-confgen

# 2. Compile targeting Android ARM64 in static mode without CGO
CGO_ENABLED=0 GOOS=android GOARCH=arm64 go build -ldflags "-s -w" -o libprotonconfgen.so cmd/protonvpn-wg/main.go

# 3. Move the generated binary to the Android project's jniLibs folder
cp libprotonconfgen.so ../../Mobile/Android/app/src/main/jniLibs/arm64-v8a/libprotonconfgen.so

# 4. (Optional) Audit the format of the compiled ELF binary
file libprotonconfgen.so
# Expected output: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), statically linked

readelf -h libprotonconfgen.so
# Expected output: Machine: AArch64, OS/ABI: UNIX - System V
```

---

## 7. Security, Antiban and VirusTotal Reports

1. **Zero Binary Modification**: There is no DLL injection, in-memory hooking (*API hooking*) or modification of Discord's `app.asar` or APK.
2. **Compliance with Discord Terms**: Discord allows connections through corporate networks, VPNs and proxy tunnels. The method used replicates a normal network environment.
3. **Data Privacy**: The tunnel performs no packet inspection (*Deep Packet Inspection*) and does not decrypt TLS/HTTPS payloads (WebRTC DTLS/SRTP are kept end to end).
4. **Official VirusTotal Report & Cryptographic Integrity (v3.5.0)**:

| Platform | Edition | Binary | VirusTotal Status | Official SHA-256 Hash |
| :--- | :---: | :--- | :---: | :--- |
| **Android** | Mobile | `ARDiscordBypass.apk` | [**0/75 Detections (100% Clean)**](https://www.virustotal.com/gui/file/3b4891d8e91de6689b1523c59e2aa8f291e8b40363c69efdb89a70668682db2c?nocache=1) | `3b4891d8e91de6689b1523c59e2aa8f291e8b40363c69efdb89a70668682db2c` |
| **Linux (x86_64)** | CLI | `ARDiscordBypass_linux` | [**0/75 Detections (100% Clean)**](https://www.virustotal.com/gui/file/c1675e9cbadda07ba2e7535981bd80e942bfd0c46796fcd35d980dd2860761f1?nocache=1) | `c1675e9cbadda07ba2e7535981bd80e942bfd0c46796fcd35d980dd2860761f1` |
| **Linux (x86_64)** | GUI | `ARDiscordBypass_gui_linux` | [**0/75 Detections (100% Clean)**](https://www.virustotal.com/gui/file/6e6cb8b1e5815ef4faefd02a5b75502fa85ca81e0b81d3c480e2949bf3bfea8e?nocache=1) | `6e6cb8b1e5815ef4faefd02a5b75502fa85ca81e0b81d3c480e2949bf3bfea8e` |
| **Windows (x64)** | CLI | `ARDiscordBypass.exe` | [**4/75 Detections (False Positive)**](https://www.virustotal.com/gui/file/df9983198147fb850b473ecd58f84fac72059eb9e75c54e31801c25ed1c7cecd?nocache=1) | `df9983198147fb850b473ecd58f84fac72059eb9e75c54e31801c25ed1c7cecd` |
| **Windows (x64)** | GUI | `ARDiscordBypass_gui.exe` | [**3/75 Detections (False Positive)**](https://www.virustotal.com/gui/file/0907e8d7e9ea1927fc6e5cfd35b59169d2cafe23f3a60832430031690e4468fa?nocache=1) | `0907e8d7e9ea1927fc6e5cfd35b59169d2cafe23f3a60832430031690e4468fa` |

5. **Technical Analysis of the Windows False Positives**:
   - **Self-Contained Binary (PE payload embedded via `objcopy`)**: The executable embeds the complete PE file of the `proton-confgen.exe` utility and extracts it dynamically to `%LOCALAPPDATA%`. Second-tier heuristic antivirus engines frequently flag executables that write and start other `.exe` files in user folders.
   - **Full Static Linking (`-static`)**: To ensure the program runs without requiring the installation of external runtimes or Microsoft redistribution packages, the libc/libstdc++ libraries are embedded directly in the binary.
   - **Process Manipulation and Network Driver**: The invocation of WireSock (`ws_driver.sys`) and the detached startup of Discord (`CreateProcessW` with `DETACHED_PROCESS`) raise flags in static behavioral scanners.
   - **Conclusion**: Every leading industrial engine (**Microsoft Defender, Kaspersky, Bitdefender, ESET, Sophos**) classifies the binaries as **100% clean and safe**.

---

## 8. License & Terms of Use

This project is protected under the terms of the **ARGLFU (ALRI GROUP LICENSE FREE USE) Version 2 – 2026**.

- Personal, free use and redistribution in the original form are permitted.
- Reverse engineering for commercial purposes or monetization of this software is forbidden.

**ALRI GROUP** — *Innovation, Security and Performance.*
