<p align="center"><img src="assets/cover.svg" alt="Use a ready-made fan-made Rocky pet asset pack in a compatible Codex custom-pet environment." width="100%"></p>

<p align="center"><a href="README.md"><img src="assets/lang-en.svg" alt="Read in English" width="132" height="40"></a> <a href="README.zh-CN.md"><img src="assets/lang-zh.svg" alt="切换到简体中文" width="132" height="40"></a></p>

# Rocky for Codex

**Use a ready-made fan-made Rocky pet asset pack in a compatible Codex custom-pet environment.**

[Project usage and maintenance](../README.md) · [Report an issue](https://github.com/thejaytang/the-rocky-project-hail-mary-in-codex/issues)

## 1. What you can do

- Inspect the sprite contact sheet before installing the pet files.
- Use the distinct rocky1 identifier to avoid the default pet’s name.

![Rocky sprite contact sheet](../assets/contact-sheet.png)

## 2. Start here

Clone into a new folder and copy the pet directory. Check that the destination does not already contain a pet you want to keep.

```bash
git clone https://github.com/thejaytang/the-rocky-project-hail-mary-in-codex.git
cd the-rocky-project-hail-mary-in-codex
mkdir -p ~/.codex/pets
cp -R pets/rocky1 ~/.codex/pets/
```

## 3. Use cases

These are illustrative scenarios. Only explicitly linked execution artifacts represent checks performed for this update.

| Input or request | Expected result |
|---|---|
| A compatible custom-pet setup | The provided pet.json and spritesheet installed as rocky1 |

```mermaid
flowchart TD
  N0["Preview assets"]
  N1["Copy pet files"]
  N2["Select rocky1 in the host"]
  N3["Check animation in your version"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

## 4. Requirements and current limits

Fan-made material inspired by Project Hail Mary, not an official OpenAI or rights-holder asset. The atlas is 1536 × 1872 pixels. Host support depends on the installed Codex version; this documentation update does not revalidate runtime behavior. No new rights to the character or third-party material are granted here.

## 5. Documentation and sources

These links identify the implementation, operating instructions or related projects for a closer fit check.

- [Original guide](../README.md)
- [Pet descriptor](../pets/rocky1/pet.json)
- [Sprite atlas](../pets/rocky1/spritesheet.webp)

## 6. License and maintenance

No repository-wide license is declared at the root. This presentation update does not change the terms of code, data or third-party material; confirm permission for the material you want to reuse.

This is the public introduction. Linked project documents remain authoritative for operation, constraints and maintenance. Presentation updated: 2026-09-22.

<!-- storage-location -->
---

Storage: materials for this project that are not code (data, documents, large files), if any, are kept in the owner's Google Drive at `归档/ai-lab/the-rocky-project-hail-mary-in-codex/`.
