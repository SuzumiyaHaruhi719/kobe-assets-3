# KOBE 回放播放器地形资源（kobe-assets-3）

KOBE 回放播放器使用的地形文件，由 GitHub Pages 发布，播放器按分段（Range）读取。每个文件的地址、字节数和 SHA-256 见播放器仓库的 `assets/manifest.json`。

## 资源文件

| 文件 | 内容 | 来源 |
| --- | --- | --- |
| `krymsk.kvt.gz` | 地图 krymsk 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `bulge.kvt.gz` | 地图 bulge 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `berlin.kvt.gz` | 地图 berlin 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `air_africa_desert.kvt.gz` | 地图 air_africa_desert 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `hurtgen.kvt.gz` | 地图 hurtgen 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `sicily.kvt.gz` | 地图 sicily 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `mozdok_winter.kvt.gz` | 地图 mozdok_winter 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `zhengzhou.kvt.gz` | 地图 zhengzhou 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `stalingrad_w.kvt.gz` | 地图 stalingrad_w 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `tunisia.kvt.gz` | 地图 tunisia 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `khalkhin_gol.kvt.gz` | 地图 khalkhin_gol 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `air_ladoga.kvt.gz` | 地图 air_ladoga 的高程和战术地图 | 由 War Thunder 游戏文件转换 |
| `afghanistan.kvt.00.gz` 至 `afghanistan.kvt.01.gz` | 地图 afghanistan 的高程和卫星底图，分 2 卷 | 由 DCS World 游戏文件转换 |
| `falklands.kvt.gz` | 地图 falklands 的高程和卫星底图 | 由 DCS World 游戏文件转换 |
| `germany_cold_war.kvt.gz` | 地图 germany_cold_war 的高程和卫星底图 | 由 DCS World 游戏文件转换 |

`.gz` 结尾的文件**不是 gzip 压缩文件**，内容是原始的 KVT1 地形字节，不要解压。使用 `.gz` 扩展名，是为了让 GitHub Pages 按原始字节发送，并正确响应分段（Range）请求。分卷文件按卷号顺序拼接起来，就是完整的 KVT1 文件。

## 数据来源和权利声明

- War Thunder 及其模型和地图数据归 Gaijin Entertainment 所有。
- DCS World 及其地形数据归 Eagle Dynamics SA 所有。
- ACMI 是 Tacview（Raia Software）的文件格式。
- 本项目是非官方的玩家项目，与上述公司没有关联，也没有得到它们的认可或授权。
- 权利人如要求移除相关文件，请在本仓库提交 issue。

## English summary

Terrain files of the KOBE replay viewer, served by GitHub Pages and read with HTTP range requests. The data were converted from War Thunder (Gaijin Entertainment) and DCS World (Eagle Dynamics SA) game files; all rights remain with their owners. This is an unofficial fan project, not affiliated with or endorsed by Gaijin Entertainment, Eagle Dynamics or Raia Software (Tacview). Rights holders can request removal by opening an issue. The `.gz` files hold raw KVT1 terrain bytes, not gzip data; volumes concatenated in order give the complete file.
