# The Rocky (Project Hail Mary) in Codex

<p>
  <a href="#中文"><kbd>中文</kbd></a>
  <a href="#english"><kbd>English</kbd></a>
</p>

![Rocky contact sheet](assets/contact-sheet.png)

## 中文

这是一个可直接应用的 Codex 自定义宠物资源包。它把《挽救计划》中的 Rocky 形象做成 Codex 宠物，用户不需要再花费 token 重新制作。

资源已经包含：

- `pets/rocky1/pet.json`
- `pets/rocky1/spritesheet.webp`
- `assets/contact-sheet.png`

安装方式：

```bash
mkdir -p ~/.codex/pets
cp -R pets/rocky1 ~/.codex/pets/rocky1
```

安装后，在 Codex 的自定义宠物设置里选择 `rocky1`。

说明：

- `rocky1` 是自定义宠物 id，避免和 Codex 默认的 Rocky 重名。
- 这是 fan-made 资源，不是 OpenAI 或《Project Hail Mary》的官方资源。
- `spritesheet.webp` 已按 Codex pet atlas 规格打包，尺寸为 `1536x1872`。

## English

This is a ready-to-use custom Codex pet package. It turns Rocky from Project Hail Mary into a Codex pet, so users can apply it directly without spending extra tokens to generate their own version.

Included files:

- `pets/rocky1/pet.json`
- `pets/rocky1/spritesheet.webp`
- `assets/contact-sheet.png`

Install:

```bash
mkdir -p ~/.codex/pets
cp -R pets/rocky1 ~/.codex/pets/rocky1
```

Then select `rocky1` from the custom pet settings in Codex.

Notes:

- `rocky1` is used as the custom pet id to avoid a name conflict with the default Codex Rocky.
- This is a fan-made asset, not an official OpenAI or Project Hail Mary asset.
- `spritesheet.webp` is packaged for the Codex pet atlas format at `1536x1872`.
