# 📦 Bedrock Offsets Archive

A community archive of **Minecraft Bedrock Edition (Android)** offsets for `libminecraftpe.so`, generated automatically by **Bedrock Offsets Extractor**, the first automatic offset extractor for Android.

![Latest MCBE](https://img.shields.io/badge/Latest%20MCBE-1.26.70.3-green)
![Platform](https://img.shields.io/badge/Platform-Android-brightgreen)
![Format](https://img.shields.io/badge/Format-JSON-blue)
![Tool](https://img.shields.io/badge/Extractor-Closed%20Source-red)

---

## ✨ What is this?

Every Minecraft Bedrock update shifts function addresses and structure offsets, which breaks mods, tools and research projects. Finding them again by hand takes hours.

This repo stores offsets extracted **automatically** by Bedrock Offsets Extractor, so you can grab them for any supported version instead of reversing the binary yourself.

## 🤖 About the Extractor

**Bedrock Offsets Extractor** is an Android app that:

- Automatically extracts offsets from the Minecraft Bedrock APK
- Sorts results into categories (entities, rendering, networking, etc.)
- Includes byte signatures and file offsets for each entry
- Exports everything as a ready-to-use ZIP of JSON files
- Needs no manual reverse engineering

> 🔒 **The extractor's source code is private.** This is intentional, to prevent it from being copied, resold or used for malicious purposes. This repo only contains the offsets it generates.

## 🌐 Web index

**[https://lynxifyy.github.io/Minecraft-bedrock-offsets-/](https://lynxifyy.github.io/Minecraft-bedrock-offsets-/)** — a terminal-style index of every archive with search, filters, per-version stats
and a download window for each zip. Pixel font, CRT glow, no JavaScript frameworks.

## ⬇️ Downloads

Every archive below is the unmodified `BEDROCK_OFFSETS_<version>.zip` produced by the extractor,
attached to its own GitHub release. `1.21.132.1` → `1.26.70.3`, 26 releases.

| MCBE | archive | classes | vtable slots | functions | size | download |
|---|---|---|---|---|---|---|
| **1.21.132** | `1.21.132.1` | 45,828 | 662,686 | 603,631 | 159.4 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.21.132.1/BEDROCK_OFFSETS_1.21.132.1.zip) |
| **26.0** | `1.26.0.2` | 47,011 | 678,262 | 619,395 | 164.5 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.0.2/BEDROCK_OFFSETS_1.26.0.2.zip) |
| **26.1** | `1.26.1.1` | 47,011 | 678,262 | 619,396 | 164.5 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.1.1/BEDROCK_OFFSETS_1.26.1.1.zip) |
| **26.2** | `1.26.2.1` | 47,011 | 678,262 | 619,397 | 164.5 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.2.1/BEDROCK_OFFSETS_1.26.2.1.zip) |
| **26.3** | `1.26.3.1` | 47,011 | 678,262 | 619,397 | 164.5 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.3.1/BEDROCK_OFFSETS_1.26.3.1.zip) |
| **26.10** | `1.26.10.4` | 48,376 | 695,751 | 639,048 | 172.3 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.10.4/BEDROCK_OFFSETS_1.26.10.4.zip) |
| **26.12** | `1.26.12.2` | 48,372 | 695,714 | 639,009 | 172.3 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.12.2/BEDROCK_OFFSETS_1.26.12.2.zip) |
| **26.13** | `1.26.13.1` | 48,372 | 695,716 | 639,009 | 172.2 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.13.1/BEDROCK_OFFSETS_1.26.13.1.zip) |
| **26.20** | `1.26.20.4` | 50,196 | 699,050 | 665,746 | 179.2 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.20.4/BEDROCK_OFFSETS_1.26.20.4.zip) |
| **26.21** | `1.26.21.1` | 50,197 | 699,050 | 665,755 | 179.2 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.21.1/BEDROCK_OFFSETS_1.26.21.1.zip) |
| **26.22** | `1.26.22.1` | 50,197 | 699,050 | 665,755 | 179.2 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.22.1/BEDROCK_OFFSETS_1.26.22.1.zip) |
| **26.23** | `1.26.23.1` | 50,197 | 699,050 | 665,755 | 179.2 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.23.1/BEDROCK_OFFSETS_1.26.23.1.zip) |
| **26.30** | `1.26.30.5` | 51,835 | 699,050 | 687,293 | 178.9 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.30.5/BEDROCK_OFFSETS_1.26.30.5.zip) |
| **26.31** | `1.26.31.1` | 51,836 | 699,050 | 687,305 | 178.9 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.31.1/BEDROCK_OFFSETS_1.26.31.1.zip) |
| **26.32** | `1.26.32.2` | 51,839 | 699,050 | 687,300 | 179.0 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.32.2/BEDROCK_OFFSETS_1.26.32.2.zip) |
| **26.33** | `1.26.33.1` | 51,838 | 699,050 | 687,300 | 179.0 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.33.1/BEDROCK_OFFSETS_1.26.33.1.zip) |
| **26.40** | `1.26.40.5` | 54,147 | 699,050 | 738,201 | 168.9 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.40.5/BEDROCK_OFFSETS_1.26.40.5.zip) |
| **26.44** | `1.26.44.3` | 54,144 | 699,050 | 738,169 | 169.0 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.44.3/BEDROCK_OFFSETS_1.26.44.3.zip) |
| **26.45** | `1.26.45.1` | 54,144 | 699,050 | 738,168 | 169.0 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.45.1/BEDROCK_OFFSETS_1.26.45.1.zip) |
| **26.50** | `1.26.50.4` | 56,013 | 699,050 | 767,473 | 173.3 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.50.4/BEDROCK_OFFSETS_1.26.50.4.zip) |
| **26.51** | `1.26.51.1` | 56,013 | 699,050 | 767,474 | 173.3 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.51.1/BEDROCK_OFFSETS_1.26.51.1.zip) |
| **26.52** | `1.26.52.3` | 56,013 | 699,050 | 767,474 | 173.3 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.52.3/BEDROCK_OFFSETS_1.26.52.3.zip) |
| **26.60** | `1.26.60.4` | 58,215 | 699,050 | 805,192 | 175.0 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.60.4/BEDROCK_OFFSETS_1.26.60.4.zip) |
| **26.62** | `1.26.62.1` | 58,215 | 699,050 | 805,193 | 175.0 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.62.1/BEDROCK_OFFSETS_1.26.62.1.zip) |
| **26.66** | `1.26.66.1` | 58,215 | 699,050 | 805,195 | 175.0 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.66.1/BEDROCK_OFFSETS_1.26.66.1.zip) |
| **26.70** | `1.26.70.3` | 516 | 6,109 | 834,586 | 21.2 MiB | [zip](https://github.com/Lynxifyy/Minecraft-bedrock-offsets-/releases/download/1.26.70.3/BEDROCK_OFFSETS_1.26.70.3.zip) |

## 📁 Repository Structure

```
BEDROCK_OFFSETS_1.21.132.1.zip   ← release asset, one per version
BEDROCK_OFFSETS_1.26.0.2.zip
...
BEDROCK_OFFSETS_1.26.70.3.zip    ← latest
└── (extracted layout inside each zip)
    ├── INTERNALCPP/
    │   ├── INTERNALCPP_ACTOR_ENTITY_<version>.json
    │   ├── INTERNALCPP_RENDERING_<version>.json
    │   └── ...
    └── JNI/
        └── JNI_OFFSETS_<version>.json
```

Each version is the unmodified output of the extractor: `BEDROCK_OFFSETS_<version>.zip`.

## 🗂️ Output Folders

### `INTERNALCPP` (internal C++)
Offsets for the internal C++ code of the game, split into one JSON file per category:

| Category | Contents |
|----------|----------|
| `ACTOR_ENTITY` | Actors and entities |
| `AUDIO` | Sound and audio |
| `BLOCK_PLACEMENT` | Block placing logic |
| `CLIENT_GAME` | Client and game classes |
| `COMBAT` | Combat and damage |
| `COMMANDS` | Command system |
| `ECS` | Entity component system |
| `INDEX` | Index of the extracted data |
| `INPUT` | Input handling |
| `INVENTORY_ITEMS` | Inventory and items |
| `MOVEMENT` | Movement and physics |
| `NETWORK_PACKETS` | Networking and packets |
| `RENDERING` | Rendering |
| `SCRIPTING` | Scripting API |
| `UI_SCREENS` | UI and screens |
| `WORLD_LEVEL` | World and level |
| `THIRDPARTY` (+ parts) | Bundled third-party libraries |
| `OTHER_NAMED` (+ parts) | Named symbols that fit no other category |
| `UNNAMED` (+ parts) | Functions found without a symbol name |

Large categories are split into `_PART_02`, `_PART_03`, etc.

### `JNI`
`JNI_OFFSETS_<version>.json` contains offsets for the game's JNI (Java ↔ native) functions.

## 🚀 Usage

Every file starts with metadata (schema version, generator, source APK and APK version), followed by the offset entries.

### Example

```json
{
  "schemaVersion": 1,
  "generatedBy": "Bedrock Offsets Extractor",
  "source": {
    "apk": "minecraft.apk",
    "apkVersion": "1.26.60.4"
  },
  "entries": [
    {
      "name": "ExampleClass::exampleFunction",
      "fileOffset": "0x1234567",
      "signature": "?? ?? D1 FD ?B ?? A9 F6"
    }
  ]
}
```

> Field names may vary slightly between categories. Check the file you're using.

- **`fileOffset`**: position of the function/field in `libminecraftpe.so`
- **`signature`**: byte pattern (`??` = wildcard) for re-finding it after an update

### C++ example

```cpp
uintptr_t base = GetModuleBase("libminecraftpe.so");
void* func = (void*)(base + 0x1234567); // fileOffset from the JSON
```

## 📋 Supported Versions

All 26 releases from `1.21.132` to `26.70` are archived, each with `INTERNALCPP` + `JNI` output.
See the download table above for per-version class, vtable and function counts.

## ⚠️ Disclaimer

- Offsets are **version-specific**. Using the wrong version's offsets will crash the game.
- They are extracted automatically, so **some may be inaccurate**, especially in the `UNNAMED` files. Verify before relying on them.
- This project is for **educational and research purposes**.
- Not affiliated with, endorsed by, or associated with Mojang Studios or Microsoft. *Minecraft* is a trademark of Mojang AB.
- Don't use this on servers or realms where modifications are against the rules. You are responsible for how you use it.

## 🤝 Contributing

Found a wrong offset or want to verify one?

1. Open an [issue](../../issues) with the version, file name and entry
2. Or send a Pull Request with the fix and how you verified it

## 💬 Contact

- Discord: `your_tag`
- Telegram: `@your_handle`
- Issues: [GitHub Issues](../../issues)

---

⭐ If this saved you time, consider starring the repo!
