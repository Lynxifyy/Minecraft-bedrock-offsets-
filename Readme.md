# 📦 Bedrock Offsets Archive

A community archive of **Minecraft Bedrock Edition (Android)** offsets for `libminecraftpe.so`, generated automatically by **Bedrock Offsets Extractor**, the first automatic offset extractor for Android.

![Latest MCBE](https://img.shields.io/badge/Latest%20MCBE-1.26.60.4-green)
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

## 📁 Repository Structure

```
├── 1.26.60.4/
│   ├── INTERNALCPP/
│   │   ├── INTERNALCPP_ACTOR_ENTITY_1.26.60.4.json
│   │   ├── INTERNALCPP_RENDERING_1.26.60.4.json
│   │   └── ...
│   └── JNI/
│       └── JNI_OFFSETS_1.26.60.4.json
├── 1.26.xx.x/
├── CHANGELOG.md
└── README.md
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

| MCBE Version | INTERNALCPP | JNI | Status |
|--------------|:-----------:|:---:|--------|
| 1.26.60.4    | ✅          | ✅  | Latest |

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
