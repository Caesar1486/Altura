# ApexWorld

ApexWorld 是 LeviLamina 的三维度世界高度 MOD，主世界、下界、末地分别设置最低 Y 和最高 Y 的边界。单维度对齐后总高度上限 4096 格，纯服务端 MOD 实现，不改 BDS 核心文件。配置任意字段非法会整份回退到上一次合法配置，并写回 `config.json`。

## English

**ApexWorld — per-dimension min/max Y for LeviLamina, as a server-side mod.**

Each dimension has its own `min` / `max` bounds; `max` is exclusive, so the highest placeable Y is `max - 1`. Input range is -32768..32767 with 16-block inward alignment and a 4096-block total height cap per dimension. Invalid configs are rejected as a whole and rolled back to the last known good config.

[![版本](https://img.shields.io/github/v/release/Caesar1486/ApexWorld-LL?color=007ec6)](https://github.com/Caesar1486/ApexWorld-LL/releases/latest)
[![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-LeviLamina-2563eb)](https://github.com/LiteLDev/LeviLamina)
[![维度](https://img.shields.io/badge/%E7%BB%B4%E5%BA%A6-%E4%B8%BB%E4%B8%96%E7%95%8C%20%2F%20%E4%B8%8B%E7%95%8C%20%2F%20%E6%9C%AB%E5%9C%B0-7c3aed)](https://github.com/Caesar1486/ApexWorld-LL/blob/main/README.md)
[![高度](https://img.shields.io/badge/%E9%AB%98%E5%BA%A6-%E4%B8%8A%E4%B8%8B%E9%99%90%E7%8B%AC%E7%AB%8B%E9%85%8D%E7%BD%AE-8b5cf6)](https://github.com/Caesar1486/ApexWorld-LL/blob/main/README.md)
[![范围](https://img.shields.io/badge/%E8%8C%83%E5%9B%B4-4096%20%E6%A0%BC%E5%86%85-dc2626)](https://github.com/Caesar1486/ApexWorld-LL/blob/main/README.md)
[![重载](https://img.shields.io/badge/%E9%87%8D%E8%BD%BD-%E6%8C%87%E4%BB%A4%E9%87%8D%E8%BD%BD%E9%85%8D%E7%BD%AE-f59e0b)](https://github.com/Caesar1486/ApexWorld-LL/blob/main/README.md)

## 环境要求

| 项 | 要求 |
| --- | --- |
| 服务端 | Bedrock Dedicated Server 1.26.60（Windows x64） |
| 加载器 | LeviLamina 26.60.14 |
| 前置 | 无 |

## 安装

1. 备份整个服务端和世界目录。
2. 下载 [ApexWorld-LL-1.0.0.zip](https://github.com/Caesar1486/ApexWorld-LL/releases/latest)，解压得到 `ApexWorld` 文件夹。
3. 把 `ApexWorld` 文件夹放进服务端 `mods/`（旧版 PreLoader 使用 `plugins/`），重启服务端。

首次启动会生成 `mods/ApexWorld/config/config.json` 和 `mods/ApexWorld/config/config.last-good.json`。修改配置后重启，或在控制台执行 `apexworld reload`。

## 配置

```json
{
  "version": 1,
  "overworld": {
    "min": -64,
    "max": 320
  },
  "nether": {
    "min": 0,
    "max": 128
  },
  "the_end": {
    "min": 0,
    "max": 256
  }
}
```

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `version` | `1` | 配置版本；缺失按 `1` 处理，出现时只能为整数 `1` |
| `overworld.min` / `overworld.max` | `-64` / `320` | 主世界最低 Y 与上界（不含），默认最高可放置 Y 为 319 |
| `nether.min` / `nether.max` | `0` / `128` | 下界最低 Y 与上界（不含），默认最高可放置 Y 为 127 |
| `the_end.min` / `the_end.max` | `0` / `256` | 末地最低 Y 与上界（不含），默认最高可放置 Y 为 255 |

### 校验与对齐

- `min`、`max` 必须是 JSON 整数，允许输入范围 `-32768～32767`，且 `min < max`。
- 对齐向内取整：`min` 向上取到 16 的倍数，`max` 向下取到 16 的倍数。例如 `-100～400` 生效为 `-96～400`，最高可放置 Y 为 399。
- 对齐后总高度必须在 16～4096 格之间；`max` 是上界，不是最高可放置 Y。
- 任一字段缺失、类型错误、超出输入范围、`min >= max`、对齐后不足 16 格、对齐后总高度超过 4096 格或 JSON 损坏，整份配置拒绝加载，按顺序回退：
  1. 读取 `config.last-good.json`，校验通过后把原文写回 `config.json`；
  2. 上次合法配置也不存在或损坏，使用内置默认配置，并同时写回 `config.json` 和 `config.last-good.json`；
  3. 启动日志输出非法字段、非法值和回退后的生效范围。

合法配置加载时会把原文写入 `config.last-good.json`。超出上限会被拒绝并回退，不会截断后继续使用。

### 生效方式

- MOD 启用时校验并写入三个维度的高度范围：`Dimension::mHeightRange` 与对应 `BlockSource` 的高度缓存同步修改，区块生成、方块放置与破坏、实体移动按新范围执行。
- 重启后补丁在维度就绪后生效，已写入的高处方块保留；停用 MOD 不会在停服保存前恢复原版高度，避免高处方块被截断。
- 每 tick 检查在线玩家所在维度，越界位置钳制回当前维度范围；不修改配置文件。

## 高度稳定性

| 配置范围 | 原版客户端 | 稳定性 | 可能出现的情况 |
| --- | --- | --- | --- |
| 主世界 `-64～320`，下界 `0～128`，末地 `0～256`（默认） | 可直接进入 | 最高 | 与原版行为一致，服务端按原版逻辑运行 |
| 任一维度超出原版范围，总高度在 1024 格以内 | 需要能识别自定义高度的客户端 | 中 | 服务端可生成、保存和读写区块；子区块数量增加，内存与存档体积上升；原版客户端可能无法显示范围外区域 |
| 总高度 1024～4096 格（如 `-2048～2048`） | 需要能识别自定义高度的客户端 | 低 | 单区块最多 256 个子区块；方块设置在两端边界及重启持久化正常；大量区块同时加载会增加内存、存档和网络开销，可能出现卡顿或客户端连接失败 |
| 整体平移的极端范围（如 `-32768～-28672`） | 需要能识别自定义高度的客户端 | 低 | 输入在允许范围内且总高不超过 4096；服务端可以应用，但原版世界生成、地形与部分结构逻辑按固定高度工作，可能异常，必须先备份并单独测试世界 |
| 总高度超过 4096 格、超出 `-32768～32767` 或格式错误 | — | 拒绝加载 | 整份回退 `config.last-good.json`；无合法历史时回退默认配置并写回文件 |

BDS 1.26 的区块与子区块存储按单维度总高 4096 格设计，当前纯服务端补丁实测上限为 4096 格；`-32768～32767` 两端同时拉满会被拒绝并回退，不做截断。

建议只扩大实际要用的维度；三个维度同时拉到 4096 格会显著增加内存和存档体积。

## 命令

| 命令 | 说明 |
| --- | --- |
| `/apexworld status` | 查看配置来源、三个维度的配置值与生效范围 |
| `/apexworld reload` | 重新读取配置并应用，配置非法时整份回退 |
| `/apexworld reset` | 将各维度当前高度恢复为原版值，不修改配置文件 |

别名 `/aw`，权限等级 1（GameDirectors，默认 OP）。`/apexworld reload` 不重建已加载区块，完整生效需要重启服务端。

## 更新记录

### 1.0.0
1. 支持主世界、下界、末地分别配置最低与最高 Y。
2. 单维度对齐后总高度上限 4096 格，配置超限整份回退 `config.last-good.json`。
3. 支持越界玩家位置钳制。

## 已知限制

- 仅支持 BDS 1.26.60（Windows x64）与 LeviLamina 26.60.14；其他版本的类布局不同，需要重新适配。
- 单维度总高度上限 4096 格，不支持把 `-32768～32767` 两端同时拉满。
- 超出原版客户端范围的高度需要客户端能够识别自定义高度，原版客户端可能无法显示或连接。
- 只修改高度范围，不生成额外地形；扩展区域是空气。
- 修改高度不会重建已加载区块，完整生效需要重启服务端。

## 许可

闭源发布。下载的压缩包可自由用于自己的服务器，不要二次分发或转卖。
