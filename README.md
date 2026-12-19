# Nebula Client

**Nebula Client** is a modern Minecraft launcher engineered for clean instance isolation, multi-loader mod management, and custom 3D skins and capes.

Created by **Roop Majumder**.

---

## How to Download & Install

1. Open the [Nebula Client Releases](https://github.com/RoopMajumder/nebula/releases) page.
2. Under the latest release, download the Windows installer (`Nebula Client Setup *.exe`).
3. Run the installer and follow the setup prompts to install Nebula Client.
4. Launch **Nebula Client** from your Start Menu or Desktop shortcut.

### System Requirements
- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Java:** Automatically detected on your system, with one-click Java 21 provisioning built in if needed
- **Data Storage:** `%APPDATA%\.nebula` (configurable in Settings)

---

## How Nebula Client Works

### 1. Isolated Game Installations
Every profile and installed modpack runs in its own isolated folder under `%APPDATA%\.nebula\instances`. Each installation can have its own:
- Minecraft version (Release, Snapshot, Old Beta, or Old Alpha)
- Mod loader (Vanilla, Fabric, Quilt, Forge, or NeoForge)
- Custom Minecraft item icon
- Memory allocation (min/max RAM), Java executable, and JVM/game arguments
- Independent `mods`, `resourcepacks`, `shaderpacks`, `datapacks`, `config`, and `saves` folders

### 2. Multi-Loader & Modpack Engine
- **Built-in Catalogs:** Search and install mods, modpacks, resource packs, shaders, and datapacks from both **Modrinth** and **CurseForge**.
- **Automatic Dependencies:** Required dependency mods are resolved and downloaded automatically.
- **One-Click Modpacks:** Installing a modpack creates a pre-configured isolated installation automatically. When you click **Launch**, Nebula downloads the required Minecraft version and mod loader if not already present.
- **Content Manager:** Enable, disable, or delete installed mods, packs, and shaders per installation, or export a shareable Nebula modpack manifest.

### 3. Nebula Accounts & 3D Cosmetics
- **Independent Accounts:** Nebula Accounts are independent from Microsoft and Mojang accounts. Create an account in the launcher or on the website Account Portal.
- **15-Day Username Cooldown:** Both your Nebula username and linked Minecraft username can be updated once every 15 days.
- **In-Game Skins & Capes:** Upload custom PNG skins (`64x64` or `64x32`, Classic or Slim) and capes (`64x32`) on either the desktop launcher or the website. Changes sync automatically and render in-game via the Nebula Skin Server.

### 4. Verified Downloads & Diagnostics
- Game files, libraries, assets, and mods are verified with SHA-1 checksums using configurable concurrent download streams and retries.
- Monitor real-time game output from the Dashboard's **Game Console** and inspect local diagnostics in **Settings**.

---

## Disclaimer

Nebula Client is an independent Minecraft launcher project. It is not an official Minecraft product and is not approved by or associated with Mojang AB or Microsoft Corporation.
