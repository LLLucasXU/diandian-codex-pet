# 点点 Codex 桌宠

点点是一只安静、温和的小猫桌宠，适用于 Codex 桌面应用的自定义宠物目录。仓库中已经包含可直接安装的 `pet.json` 和 `spritesheet.webp`。

![点点动作预览](previews/contact-sheet.png)

## 下载与安装

从 GitHub 下载仓库或 Release 压缩包后，把 `pets/diandian` 文件夹复制到 Codex 的自定义宠物目录：

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.codex\pets\diandian"
Copy-Item -Recurse -Force ".\pets\diandian\*" "$HOME\.codex\pets\diandian\"
```

macOS/Linux:

```bash
mkdir -p ~/.codex/pets/diandian
cp -R ./pets/diandian/* ~/.codex/pets/diandian/
```

安装后重启 Codex 桌面应用，并在宠物设置里选择“点点”。

## 仓库结构

```text
pets/diandian/
  pet.json
  spritesheet.webp
previews/
  contact-sheet.png
  videos/*.mp4
metadata/
  validation.json
  run-summary.json
```

## 规格

- 宠物 ID：`diandian`
- 显示名称：点点
- 图集尺寸：`1536 x 1872`
- 单帧尺寸：`192 x 208`
- 动作：`idle`、`running-right`、`running-left`、`waving`、`jumping`、`failed`、`waiting`、`running`、`review`
- 校验结果：`metadata/validation.json` 中 `ok: true`，无 errors / warnings

## 许可

本仓库以 MIT License 发布。你可以自由下载、使用、修改和分发，详见 [LICENSE](LICENSE)。
