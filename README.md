<div align="center">

<img src=".github/logo.png" alt="Tatsat Param Logo" width="84" />

# Tatsat Param Desktop
### *by Invigorsmind*

**Official Distribution Hub for Signed Tatsat Param Desktop Installers & Updates**

*A recording is a building brick. A test is a room with plumbing and furnishing.*

[![Latest Desktop Release](https://img.shields.io/github/v/release/automationverma/param-desktop-releases?display_name=tag&style=for-the-badge&color=d97706&label=Latest%20Desktop)](https://github.com/automationverma/param-desktop-releases/releases/latest)
[![Release Date](https://img.shields.io/github/release-date/automationverma/param-desktop-releases?style=for-the-badge&color=0f172a&label=Released)](https://github.com/automationverma/param-desktop-releases/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/automationverma/param-desktop-releases/total?style=for-the-badge&color=15803d&label=Downloads)](https://github.com/automationverma/param-desktop-releases/releases)

![Windows x64](https://img.shields.io/badge/Windows-x64-0f172a?style=flat-square&logo=windows11&logoColor=white)
![macOS Apple Silicon](https://img.shields.io/badge/macOS-Apple%20Silicon%20(arm64)-0f172a?style=flat-square&logo=apple&logoColor=white)
![Bundled Java 25](https://img.shields.io/badge/Runtime-Bundled%20Java%2025-d97706?style=flat-square)
![Minisign Verified](https://img.shields.io/badge/Updater-Ed25519%20Minisign%20Verified-15803d?style=flat-square)

<br />

[**Download Latest Release**](https://github.com/automationverma/param-desktop-releases/releases/latest) &nbsp;•&nbsp;
[**Release Notes**](https://github.com/automationverma/param-desktop-releases/releases/latest/download/RELEASE_NOTES.md) &nbsp;•&nbsp;
[**SHA-256 Checksums**](https://github.com/automationverma/param-desktop-releases/releases/latest/download/checksums.sha256) &nbsp;•&nbsp;
[**Param Runtime**](https://github.com/automationverma/param-runtime) &nbsp;•&nbsp;
[**Request License**](mailto:info@tatsat.tech?subject=Tatsat%20Param%20Early%20Access%20License%20Request)

</div>

---

> [!NOTE]
> **Official Distribution Repository** — This repository hosts immutable, cryptographically signed desktop installers, in-app updater manifests, checksums, and release notes for **Tatsat Param**. Source code is maintained privately by Invigorsmind.

## What Is Tatsat Param?

**Tatsat Param** is a local-first desktop workbench for **governed, deterministic test automation**. Instead of turning brittle raw browser clicks into fragile scripts, Param guides teams through an auditable workflow from capture to verified execution:

- **Self-Contained Desktop App** — Ships with its own private Eclipse Temurin Java 25 runtime and bundled authoring Skills. No global Java installation or manual server setup required.
- **Governed Test Authoring** — Separates reusable browser recordings from deliberate business tests with explicit intent, data boundaries, expected outcomes, and exact-revision human approval.
- **Durable Java Automation** — Generates clean, reviewable Param Java test code and runs it in isolated executions with persisted evidence.
- **Predictable Workspace Upgrades** — Updating Desktop updates the app and bundled Skills, while **existing project Runtime pins (`param.lock`) stay untouched** until you explicitly choose to upgrade them.

---

## Download & Install

Download the installer for your platform from the [**Latest Release**](https://github.com/automationverma/param-desktop-releases/releases/latest):

| Platform | Architecture | Installer Asset | In-App Updater Support |
| :--- | :--- | :--- | :--- |
| **Windows** | `x64` (Windows 10 / 11) | `Tatsat_Param_<version>_x64-setup.exe` | Signed NSIS upgrade (`*.exe.sig`) |
| **macOS** | `arm64` (Apple Silicon) | `Tatsat_Param_<version>_aarch64.dmg` | Signed app archive (`Tatsat_Param.app.tar.gz` + `.sig`) |

> [!TIP]
> **Already installed?** Open **Account Menu → Check for updates** inside Tatsat Param. The app automatically verifies signatures, shows release notes before downloading, and protects open workspaces before restarting.

---

## Release Artifacts & Verification

Every published release is **immutable** and ships with verifiable integrity metadata:

| Artifact | Purpose |
| :--- | :--- |
| `Tatsat_Param_<version>_x64-setup.exe` | Windows x64 installer |
| `Tatsat_Param_<version>_aarch64.dmg` | macOS Apple Silicon disk image |
| `Tatsat_Param.app.tar.gz` | macOS Apple Silicon in-app updater bundle |
| `*.sig` | Ed25519 Minisign detached signatures verified by the desktop updater |
| [`latest.json`](https://github.com/automationverma/param-desktop-releases/releases/latest/download/latest.json) & [`latest.json.sig`](https://github.com/automationverma/param-desktop-releases/releases/latest/download/latest.json.sig) | Signed desktop update feed manifest |
| [`checksums.sha256`](https://github.com/automationverma/param-desktop-releases/releases/latest/download/checksums.sha256) | SHA-256 digests for every artifact in the release |
| [`RELEASE_NOTES.md`](https://github.com/automationverma/param-desktop-releases/releases/latest/download/RELEASE_NOTES.md) | Human-readable summary of what changed and any required actions |

### How Signed Updates Work

```mermaid
flowchart LR
    A["Tatsat Param Desktop"] -->|"1. Fetch feed + sig"| B["latest.json & latest.json.sig"]
    B -->|"2. Verify Ed25519 signature"| C{"Embedded Public Key"}
    C -->|"Valid & compatible"| D["Show Release Notes to User"]
    D -->|"3. User clicks Download"| E["Download Platform Package + .sig"]
    E -->|"4. Verify Hash & Signature"| F{"Integrity Check"}
    F -->|"Verified"| G["Install & Restart (Projects Untouched)"]
    C -->|"Invalid / Expired"| X["Reject Update"]
    F -->|"Mismatch"| X
```

<details>
<summary><strong>Verify Installer Checksums Manually (Windows & macOS)</strong></summary>

Download `checksums.sha256` alongside your installer from the [Latest Release](https://github.com/automationverma/param-desktop-releases/releases/latest), then run:

**Windows (PowerShell):**
```powershell
Get-FileHash .\Tatsat_Param_*_x64-setup.exe -Algorithm SHA256
Get-Content .\checksums.sha256
```

**macOS (Terminal):**
```bash
shasum -a 256 -c checksums.sha256 --ignore-missing
```

</details>

<details>
<summary><strong>First-Launch Notes (Early Access Builds)</strong></summary>

During Early Access, Desktop installers are signed for integrity verification while public OS-vendor trust reputation is being established:

- **Windows:** Windows SmartScreen may display *"Windows protected your PC"* on first run. Verify the SHA-256 checksum against `checksums.sha256` first, then select **More info → Run anyway** if it matches.
- **macOS:** Drag **Tatsat Param** into **Applications**. On first launch, macOS Gatekeeper may ask for confirmation — verify the SHA-256 checksum first, then open via **System Settings → Privacy & Security → Open Anyway**.
- **Security Note:** Never disable OS security features globally or install third-party root certificates.

</details>

---

## Licensing, Support & Ecosystem

- **Early Access License Keys:** Tatsat Param uses offline-verifiable Early-Access license keys (no external license server call required). To request a license key or evaluation access, email **[info@tatsat.tech](mailto:info@tatsat.tech?subject=Tatsat%20Param%20Early%20Access%20License%20Request)**.
- **Support & Security Inquiries:** Reach us at **[info@tatsat.tech](mailto:info@tatsat.tech)**.
- **Companion Runtime Distribution:** Project-pinned Java execution runtimes are published independently at [**`automationverma/param-runtime`**](https://github.com/automationverma/param-runtime).

---

<div align="center">
<sub>© Invigorsmind · Tatsat Param · <a href="mailto:info@tatsat.tech">info@tatsat.tech</a> · Built for deliberate, auditable test engineering.</sub>
</div>
