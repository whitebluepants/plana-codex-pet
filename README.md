# Plana & Kei · Codex Pets

《蔚蓝档案》的普拉娜与凯伊。下载或克隆仓库后，可离线试用指针跟随、九种动作和深浅背景。[互动预览](./preview.html) · [版本对比与制作说明](./review.html)

![普拉娜与凯伊的九种动作及十六向注视](./previews/companions.gif)

| 角色 | 目录 | 格式 | 完整动作表 |
| --- | --- | --- | --- |
| 普拉娜 · 五月初版 | `pets/plana` | v1 | [查看](./pets/plana/contact-sheet.png) |
| 普拉娜 Smooth | `pets/plana-smooth` | v2 | [查看](./pets/plana-smooth/contact-sheet.png) |
| 凯伊 (Kei) | `pets/kei` | v2 | [查看](./pets/kei/contact-sheet.png) |

## 这次更新

五月的两版普拉娜采用同一种 v1 格式。Smooth 在小尺寸下能看清侧跑时的眼睛和发梢，初版的深色轮廓更突出。本次升级沿用 Smooth 的 ID 和造型，调整了跳跃与趴倒的落点。等你回复时，她会双手合在胸前，工作时会点平板。[五月两版同尺寸对比](./previews/may-comparison.png)

v1 有 9 行、57 个动作帧，精灵图为 1536 × 1872。v2 在末尾加了两行，存放从正上方顺时针排列的 16 个注视姿势，共 73 帧，精灵图为 1536 × 2288。两种格式的单格都是 192 × 208。指针在角色中心附近时，预览会回到待机。

凯伊采用日服公开的「新身体」造型。白长发、黑色侧蝴蝶结、粉色方形光环和蓝领带是这套小人保留的识别点。[官方角色介绍](https://x.com/Blue_ArchiveJP/status/2015621284898775451) · [官方角色 PV](https://www.youtube.com/watch?v=0lDEWRX-aQI)

## 保存到 ChatGPT 账户

在支持 Pets 工具的对话里，提供角色目录中的 `spritesheet.webp`，并说明要创建新宠物，或更新账户里哪一个已有条目。两份 v2 精灵图都已通过云端校验。上传后可以在账户的宠物列表里选择角色。

## 安装到 Codex 桌面端

在仓库根目录执行下列对应命令，安装两只 v2 桌宠。每个目录只需 `pet.json` 和 `spritesheet.webp`。安装后到「设置 → 宠物」刷新并选择角色。[桌面宠物说明](https://learn.chatgpt.com/docs/pets)

**Windows PowerShell**

```powershell
$petRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
foreach ($pet in 'plana-smooth', 'kei') {
    $target = Join-Path $petRoot "pets/$pet"
    New-Item -ItemType Directory -Path $target -Force | Out-Null
    Copy-Item -LiteralPath "./pets/$pet/pet.json", "./pets/$pet/spritesheet.webp" -Destination $target -Force
}
```

**macOS / Linux**

```sh
pet_root="${CODEX_HOME:-$HOME/.codex}/pets"
for pet in plana-smooth kei
do
  mkdir -p "$pet_root/$pet"
  cp "pets/$pet/pet.json" "pets/$pet/spritesheet.webp" "$pet_root/$pet/"
done
```

想使用五月初版时，将安装名单换成 `plana` 即可。[并排预览 MP4](./previews/companions.mp4)
