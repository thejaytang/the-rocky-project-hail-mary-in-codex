<p align="center"><img src="assets/cover.zh-CN.svg" alt="在兼容 Codex 自定义宠物的环境中使用现成的同人 Rocky 资源包。" width="100%"></p>

<p align="center"><a href="README.md"><img src="assets/lang-en.svg" alt="Read in English" width="132" height="40"></a> <a href="README.zh-CN.md"><img src="assets/lang-zh.svg" alt="切换到简体中文" width="132" height="40"></a></p>

# Rocky for Codex

**在兼容 Codex 自定义宠物的环境中使用现成的同人 Rocky 资源包。**

[项目使用与维护入口](../README.md) · [报告问题](https://github.com/thejaytang/the-rocky-project-hail-mary-in-codex/issues)

## 1. 能完成什么

- 安装前可以通过精灵接触表查看资源。
- 使用独立的 rocky1 标识，避免与默认宠物同名。

![Rocky 精灵接触表](../assets/contact-sheet.png)

## 2. 从这里开始

克隆到新目录后复制宠物文件。先确认目标位置没有你需要保留的已有宠物。

```bash
git clone https://github.com/thejaytang/the-rocky-project-hail-mary-in-codex.git
cd the-rocky-project-hail-mary-in-codex
mkdir -p ~/.codex/pets
cp -R pets/rocky1 ~/.codex/pets/
```

## 3. 使用场景

以下为说明性场景；只有明确链接的运行产物才代表本次检查结果。

| 输入或请求 | 预期结果 |
|---|---|
| 兼容的自定义宠物环境 | 以 rocky1 安装所提供的 pet.json 与精灵图 |

```mermaid
flowchart TD
  N0["预览资源"]
  N1["复制宠物文件"]
  N2["在宿主中选择 rocky1"]
  N3["核对当前版本动画"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

## 4. 使用条件与当前边界

受 Project Hail Mary 启发的同人资源，并非 OpenAI 或权利方官方资源。精灵图为 1536 × 1872 像素。宿主支持取决于安装的 Codex 版本，本次文档更新没有重新验证实际运行，也不授予角色或第三方材料的新权利。

## 5. 资料与来源

下面链接指向实现、操作说明或相关项目，便于进一步判断适用性。

- [原始指南](../README.md)
- [宠物描述](../pets/rocky1/pet.json)
- [精灵图集](../pets/rocky1/spritesheet.webp)

## 6. 许可与维护

仓库尚未在根目录声明统一许可证；本次展示更新没有改变代码、数据或第三方材料的许可。复用前请确认对应材料的授权。

本页为对外介绍。具体操作、约束和维护说明以链接的项目文档为准。展示页更新：2026-09-22。
