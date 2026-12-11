# 📱 ARDiscordBypass — Android Mobile Engine

Architecture, compilation and open-source transparency guidelines documentation for the Android client of **ARDiscordBypass v3.5.0**.

---

## 📑 Table of Contents

1. [Overview & Architecture](#1-overview--architecture)
2. [Open-Source Transparency & Native Library (`libprotonconfgen.so`)](#2-open-source-transparency--native-library-libprotonconfgenso)
   - [Why is the file `.so` and stored in `jniLibs`?](#why-is-the-file-so-and-stored-in-jnilibs)
   - [Where is the source code?](#where-is-the-source-code)
   - [DNS Fallback for Android in Pure Go](#dns-fallback-for-android-in-pure-go)
3. [Strict Split-Tunneling by Application UID](#3-strict-split-tunneling-by-application-uid)
4. [Compilation & Build Instructions](#4-compilation--build-instructions)
   - [Step 1: Recompile the Go engine (Optional)](#step-1-recompile-the-go-engine-optional)
   - [Step 2: Build the APK with Gradle](#step-2-build-the-apk-with-gradle)
   - [Step 3: Installation via ADB](#step-3-installation-via-adb)
5. [Security and Antiban Guidelines](#5-security-and-antiban-guidelines)

---

## 1. Overview & Architecture

The **ARDiscordBypass** Android application was developed in **native Kotlin** using the `android.net.VpnService` component together with the official `com.wireguard.android:tunnel` library.

The application is structured into:
* **Cyberpunk / OLED Black Monospace Interface**: 4 tabs organized by category (Dashboard, Settings, Logs, About) with a slowed-down opacity transition and real-time status animations.
* **Retro-Modern Log Console**: Renders the standard output of the WireGuard tunnel and of the authentication engine with `[HH:mm:ss]` timestamps, syntax coloring and an animated blinking prompt (`alri@ardcb:~$ █`).
* **In-App Proton Authentication**: Key generation and SRP handshake directly on the mobile device, with no need for a computer or external tools.
* **Total Cleanup Modal**: Allows revoking tunnels, deleting saved sessions and restoring the factory state with a single tap.

---

## 2. Open-Source Transparency & Native Library (`libprotonconfgen.so`)

> ⚠️ **TRANSPARENCY STATEMENT: 100% Open Source, Zero Proprietary Binary Blobs.**

### Where is the source code?
The file located at:
```
Mobile/Android/app/src/main/jniLibs/arm64-v8a/libprotonconfgen.so
```
**IS NOT** a closed-source library. Its source code resides entirely in this same repository in the folder:
```
tools/proton-confgen/
```
It is written in **Go 1.22+** and implements ProtonVPN's official SRP cryptographic protocol (*Secure Remote Password* - RFC 5054), uTLS client fingerprinting and Curve25519 key generation for WireGuard.

### Why is the file `.so` and stored in `jniLibs`?
On modern Android (Android 10 / API 29 through Android 15), the operating system kernel applies strict security restrictions:
1. **W^X (*Write XOR Execute*) and SELinux Policies**:
   Any application that tries to extract an executable binary into its internal data directories (`/data/data/com.alrigroup.ardcb/` or `/data/user/0/...`) and run it via `ProcessBuilder` or `Runtime.getRuntime().exec()` is **terminated by the kernel with a permission error**:
   ```
   java.io.IOException: Cannot run program: error=13, Permission denied (EACCES)
   ```
   Even with `chmod +x` calls, the app's internal partition is mounted with the `noexec` flag.
2. **Official Android Standard**:
   To package executable support code without requiring Root privileges from the user, the Android operating system requires the file to be named with the shared library convention (`lib<name>.so`) and placed in the corresponding architecture directory (`jniLibs/arm64-v8a/`).
3. **Installation by the Package Manager**:
   With the `useLegacyPackaging = true` flag in `build.gradle.kts`, the Android installer extracts the file into the protected system library partition:
   ```
   /data/app/.../lib/arm64/libprotonconfgen.so
   ```
   This folder is mounted with legitimate execution permissions (`PROT_EXEC` / `+x`), allowing the `ProtonAuthManager.kt` class to run the process safely and capture the stdout output line by line to animate the console.

### DNS Fallback for Android in Pure Go
When compiling pure Go programs without CGO for Android (`CGO_ENABLED=0`), the Go runtime tries to query DNS servers by reading `/etc/resolv.conf`, a file that does not exist on Android (which manages DNS via the `netd` IPC daemon). This caused failures such as `lookup api.protonvpn.ch: no such host`.

To fix this in a 100% native and portable way, the file `tools/proton-confgen/cmd/protonvpn-wg/main.go` has an explicitly injected default resolver:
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

---

## 3. Strict Split-Tunneling by Application UID

ARDiscordBypass Mobile uses `addAllowedApplication` from the `VpnService.Builder` API. Only the packages corresponding to the Discord applications have their traffic routed to the `tun0` virtual interface:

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

**Guarantee for the User:**
* Mobile games (Free Fire, COD, Genshin Impact, etc.) remain 100% on the normal connection with unchanged ping.
* Banking and messaging applications (WhatsApp, Telegram) do not go through the tunnel and do not trigger security alerts for IP changes.

---

## 4. Compilation & Build Instructions

### Step 1: Recompile the Go engine (Optional)
If you made changes in `tools/proton-confgen/`, recompile the arm64 binary:
```bash
cd tools/proton-confgen
CGO_ENABLED=0 GOOS=android GOARCH=arm64 go build -ldflags "-s -w" -o libprotonconfgen.so cmd/protonvpn-wg/main.go
cp libprotonconfgen.so ../../Mobile/Android/app/src/main/jniLibs/arm64-v8a/libprotonconfgen.so
cd ../../Mobile/Android
```

### Step 2: Build the APK with Gradle
Requirements: JDK 17 and Android SDK installed.
```bash
cd Mobile/Android
./gradlew assembleDebug
```
The final `.apk` file will be generated at:
```
Mobile/Android/app/build/outputs/apk/debug/app-debug.apk
```

### Step 3: Installation via ADB
With the smartphone connected via USB cable and USB debugging enabled:
```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

---

## 5. Security and Antiban Guidelines

1. **Zero Modification**: The Discord APK is not modified or recompiled.
2. **Zero Injection**: The application uses only the standard VPN APIs of the Android operating system.
3. **Secure Private Keys**: The WireGuard key pair is generated locally in the device's RAM and written exclusively to the app's private internal storage (`ardc_vpn.conf`).
4. **No Telemetry**: ARDiscordBypass does not send reports, usage data or passwords to any third-party server or ALRI GROUP server. Communication occurs exclusively between the user's device and the ProtonVPN / Discord endpoints.
