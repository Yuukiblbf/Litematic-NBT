# Litematic-NBT(投影文件转蓝图)

将 Minecraft 的 `.litematic`（Litematica 投影文件）转换为原版结构方块 `.nbt` 蓝图文件的 Windows 桌面工具，即**投影文件转蓝图**。

## 下载

[点击下载 Litematic-NBT.exe](https://github.com/Yuukiblbf/Litematic-NBT/raw/main/Litematic-NBT.exe)

约 68.6 MB，Windows 64 位，下载后双击即可运行。转换在本机完成，不联网，支持批量处理。

## 支持的版本

- 输出为 Minecraft 1.13 及以上版本的结构 NBT 格式（`size` / `palette` / `blocks` / `entities` / `DataVersion`），保留方块状态、方块实体（箱子、告示牌等）与实体
- `DataVersion` 沿用源 litematic 的数值：源文件由哪个版本保存，输出文件即为该版本（1.13 及以上各版本格式一致）
- 已实测 1.20.4（DataVersion 2724）的投影转换正常

## 输出文件体积小的原因

- 空气方块（`minecraft:air`、`minecraft:structure_void`）全部跳过，不写入 `blocks`，仅写入非空气方块
- 每个方块仅记录坐标与调色板索引（约 30 字节）
- 输出使用 gzip 最高压缩级别（level 9）
- 实测：尺寸为 443×211×389 的建筑，总格数约 3636 万，非空气方块 172,346 个，输出 `.nbt` 文件为 566 KB（579,460 字节）

## 无大小限制

文件大小与方块数量均不设上限，可直接处理大型工程。

## 说明

- 一个 `.litematic` 文件包含多个 region 时，仅转换第一个 region（界面会给出提示）
- 转换记录保存在 `~/.litematic2nbt`
