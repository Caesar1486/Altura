# Altura

Altura 是 LeviLamina 的三维度世界高度插件，主世界、下界、末地各自设置最低 Y 和最高可放置 Y。纯服务端实现，原版客户端无需安装模组或材质包即可进入。配置任意字段非法时整份回退到上一次合法配置，并写回 `config.json`。

## English

**Altura — per-dimension min/max Y for LeviLamina, with vanilla clients.**

Each dimension has its own `min` / `max` bounds; the highest placeable Y is `max - 1`. Input range is -512..512 with 16-block inward alignment and a 1024-block total height cap per dimension. The plugin declares the configured dimensions to clients through a protocol-level dimension mapping, so no client mod is required. Invalid configs are rejected as a whole and rolled back to the last known good config.

[![版本](https://img.shields.io/github/v/release/Caesar1486/Altura?color=007ec6)](https://github.com/Caesar1486/Altura/releases/latest)
[![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-LeviLamina%2026.60.x-8b5cf6)](https://github.com/LiteLDev/LeviLamina/releases)
[![维度](https://img.shields.io/badge/%E7%BB%B4%E5%BA%A6-%E4%B8%BB%E4%B8%96%E7%95%8C%20%2F%20%E4%B8%8B%E7%95%8C%20%2F%20%E6%9C%AB%E5%9C%B0-7c3aed)](https://github.com/Caesar1486/Altura/blob/main/README.md)
[![高度](https://img.shields.io/badge/%E9%AB%98%E5%BA%A6-%E4%B8%8A%E4%B8%8B%E9%99%90%E7%8B%AC%E7%AB%8B%E9%85%8D%E7%BD%AE-8b5cf6)](https://github.com/Caesar1486/Altura/blob/main/README.md)
[![范围](https://img.shields.io/badge/%E8%8C%83%E5%9B%B4-1024%20%E6%A0%BC%E5%86%85-dc2626)](https://github.com/Caesar1486/Altura/blob/main/README.md)
[![重载](https://img.shields.io/badge/%E9%87%8D%E8%BD%BD-%E6%8C%87%E4%BB%A4%E9%87%8D%E8%BD%BD%E9%85%8D%E7%BD%AE-f59e0b)](https://github.com/Caesar1486/Altura/blob/main/README.md)

## 环境要求

| 项 | 要求 |
| --- | --- |
| 服务端 | Bedrock Dedicated Server 1.26.60（Windows x64） |
| 加载器 | LeviLamina 26.60.14 |
| 前置 | 无 |
| 客户端 | 原版客户端，无需安装模组或材质包 |

## 安装

1. 备份整个服务端和世界目录。
2. 下载 [Altura-1.2.0.zip](https://github.com/Caesar1486/Altura/releases/latest)，解压得到 `Altura` 文件夹。
3. 把 `Altura` 文件夹放进服务端 `mods/`（旧版 PreLoader 使用 `plugins/`），重启服务端。

首次启动会生成 `mods/Altura/config/config.json` 和 `mods/Altura/config/config.last-good.json`。修改配置后重启，或在控制台执行 `/altura reload`。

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
| `overworld.min` / `overworld.max` | `-64` / `320` | 主世界最低 Y 与最高可放置 Y + 1 |
| `nether.min` / `nether.max` | `0` / `128` | 下界最低 Y 与最高可放置 Y + 1 |
| `the_end.min` / `the_end.max` | `0` / `256` | 末地最低 Y 与最高可放置 Y + 1 |

配置文件始终只有一份，三个维度对象相互独立。

### 校验与对齐

- `min`、`max` 必须是 JSON 整数，允许输入范围 `-512～512`，且 `min < max`。
- 对齐向内取整：`min` 向上取到 16 的倍数，`max` 向下取到 16 的倍数。例如 `-100～400` 生效为 `-96～400`，最高可放置 Y 为 399。
- 对齐后总高度必须在 16～1024 格之间。
- 任一字段缺失、类型错误、超出输入范围、`min >= max`、对齐后不足 16 格、对齐后总高度超过 1024 格或 JSON 损坏，整份配置拒绝加载，按顺序回退：
  1. 读取 `config.last-good.json`，校验通过后把原文写回 `config.json`；
  2. 上次合法配置也不存在或损坏，使用内置默认配置，并同时写回 `config.json` 和 `config.last-good.json`；
  3. 日志输出非法字段、非法值和回退后的生效范围。

合法配置加载时会把原文写入 `config.last-good.json`。

### 生效方式

- 服务端内部维度保持原版 0/1/2；插件在协议层把主世界、下界、末地映射为客户端维度 1000/1001/1002，并在登录、切换维度、区块与子区块数据中保持维度编号一致。原版客户端直接连接，无需客户端模组、材质包或补丁。
- 插件启用和 `/altura set` 成功时校验并写入三个维度的高度范围，同时向在线玩家重新下发维度定义；重启后高度范围在世界加载前生效，已写入的高处方块保留，停用时不会提前恢复原版高度。
- 每 tick 检查在线玩家所在维度，越界位置钳制回当前维度范围，不修改配置文件。

## 高度稳定性

| 配置范围 | 原版客户端 | 稳定性 | 可能出现的情况 |
| --- | --- | --- | --- |
| 主世界 `-64～320`，下界 `0～128`，末地 `0～256`（默认） | 可直接进入 | 最高 | 与原版行为一致，服务端按原版逻辑运行 |
| 任一维度在 `-512～512` 内，总高度 16～1024 格 | 可直接进入 | 高 | 维度定义由服务端下发；子区块数量随高度增加，内存与存档体积上升 |
| 超出 `-512～512`、总高度超过 1024 格、格式错误或对齐后不足 16 格 | — | 拒绝加载 | 整份回退 `config.last-good.json`；无合法历史时回退默认配置并写回文件 |

三个维度同时拉到 1024 格会显著增加内存和存档体积，建议只扩大实际要用的维度。

## 命令

| 命令 | 说明 |
| --- | --- |
| `/altura status` | 查看配置来源、三个维度的配置值与生效范围 |
| `/altura reload` | 重新读取配置并应用，配置非法时整份回退 |
| `/altura reset` | 将各维度当前高度恢复为原版值，不修改配置文件 |
| `/altura set <overworld\|nether\|the_end> <min> <max>` | 修改单个维度的高度并写入 `config.json`，随后广播新的维度定义 |
| `/altura <overworld\|nether\|the_end> <min> <max>` | 上一条命令的简写 |

别名 `/al`，权限等级 1（GameDirectors，默认 OP）。修改高度不会重建已加载区块，完整生效需要重启服务端。

## 更新记录

### 1.2.0
1. 改为纯服务端协议映射，主世界、下界、末地分别映射为客户端维度 1000/1001/1002，原版客户端直接进入。
2. 输入范围调整为 `-512～512`，单维度总高上限 1024 格，保持 16 格向内对齐。
3. 新增 `/altura set <维度> <min> <max>` 与简写命令，修改后写入配置文件并向在线玩家广播维度定义。
4. 覆盖 LeviLamina 26.20.7、26.32.2、26.40.6、26.51.9、26.60.14 构建。

### 1.1.0
1. 源码按高度规则、配置存储、内存补丁和 MOD 入口分层。
2. 支持主世界、下界、末地分别配置最低与最高 Y。

## 已知限制

- 当前发布包以 BDS 1.26.60（Windows x64）与 LeviLamina 26.60.14 为支持环境。
- 单维度总高度上限 1024 格，单维度输入范围 `-512～512`。
- 只调整维度高度边界，不添加额外地形或结构。
- 修改高度不会重建已加载区块，完整生效需要重启服务端。

## 许可

闭源发布。下载的压缩包可自由用于自己的服务器，不要二次分发或转卖。
