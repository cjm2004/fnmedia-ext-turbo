# fnmedia-ext Turbo

> ## ⚠️ 重要更新：请使用 **v1.1.0**（基于官方 **1.4.0** full 重打包）
>
> **v1.1.0 把基线从官方的 0.2.39 一次性跟到 1.4.0**，并在其上烘焙了 13 组实测修复
> （网盘线、二级目录首开、起播分片预热、搜索相关度、选集页播放按钮、去广告、源站域名…），
> **装完即用，不需要再跑任何补丁脚本**。
>
> 👉 下载：[Releases · v1.1.0](https://github.com/cjm2004/fnmedia-ext-turbo/releases/tag/v1.1.0)
>
> 旧版本（v1.0.0 / v1.0.1）基于官方 0.2.39，功能落后一个代际，**不建议继续使用**。


**English: [README.en.md](README.en.md)**

> **飞牛影视在线扩展 · 优化版**（FNmedia-ext **Turbo**）
> 基于原版 [**yujian0815/fnmedia-ext**](https://github.com/yujian0815/fnmedia-ext) **v1.4.0**（完整构建）修改，
> 保留原版全部功能，只修实测中会出错或拖慢的地方。

[![base](https://img.shields.io/badge/based%20on-fnmedia--ext%20v1.4.0-blue)](#-基于哪个版本)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![platform](https://img.shields.io/badge/fnOS-%E2%89%A51.2.0-lightgrey)](#-安装)

---

## 🙏 首先，感谢原版

这个项目 99% 的工作量属于原作者 **[yujian0815](https://github.com/yujian0815)** 的
[**fnmedia-ext**](https://github.com/yujian0815/fnmedia-ext)。

原版做的是最难的事：在不改官方二进制、不改 nginx、不改数据库的前提下，用 Unix Socket
原子换名**可逆接管**飞牛影视入口，实现原生搜索聚合、豆瓣榜单四库、资源站海量分类四库、
m3u8/mp4 代理解析、多线路切换、播放记录与续播、应用内管理页……本仓库只是站在它的基础上，
把实际使用中踩到的坑逐个修掉，并给出量化对比。

- 原版仓库：<https://github.com/yujian0815/fnmedia-ext>
- 原版 License：MIT © 2026 yujian0815（本仓库同样以 MIT 发布，见 [LICENSE](LICENSE)）
- 如果本项目对你有帮助，**请先去给原版点个 Star**。

---

## 📌 基于哪个版本

| 项目 | 值 |
|---|---|
| **基线（Base）** | 官方 **v1.4.0** full 构建（2026-11-21 发布，当前稳定版最新） |
| 本仓库版本 | **v1.1.0** |
| 包内代码版本 `repo/VERSION` | `1.4.0`（跟随官方基线，避免官方更新器误报） |
| 是否剥离特性 | **否**。与官方 full 构建一致，`features` 开关未改 |
| 与官方 beta 的关系 | 官方另有 `v1.4.1-beta.1`（预发布，说明仅「修复bug」四字）。本版**未跟进**，原因见下 |

**为什么这次不跟 1.4.1-beta.1？**
它相对 1.4.0 的改动量很大（`app.py` **+2003 / −177 行、60 处改动块**），集中在两处我们默认用不到的地方：
小雅多季线路（默认关闭）与 iOS MKV relay 索引（我们无 iOS 客户端）。同时它**并未修**本仓库修的季卡播放、
搜索排序等问题。等官方发 1.4.1 正式版后，会升级为 Turbo v1.2.0 并把补丁迁移过去。

### 🔍 基座版本可复核

| 校验项 | 值 |
|---|---|
| 官方 `fnmedia-ext-1.4.0-full.fpk` SHA-256 | `3bff3a5aa4920513b91acf8a53a5168abf6cb921904e8ad3ebfd672adb4c394c` |
| 本仓库 `fnmedia-ext-1.1.0-full.fpk` SHA-256 | `9ab6b6a0abc9ea9eaba0ff612c9085f37b2b58186d4323d309a3c97ac05823d5` |
| 本仓库包内 `app.tgz` MD5 | `1eaad12b589a3a82f9c5a5b37ca8294f` |
| 包内 `repo/VERSION` | `1.4.0` |
| 包内 `repo/patches/` | 11 个可复跑补丁脚本（幂等、自动定位安装目录） |

安装后可在插件「管理页 → 关于」看到代码版本 `1.4.0`；或执行
`sudo appcenter-cli list | grep fnmedia` 查看应用中心版本 `1.1.0`。

---

## 📊 优化效果（同一台 fnOS、同一批影片实测）

| 场景 | 官方 1.4.0 | 本版 v1.1.0 |
|---|---|---|
| 二级目录（点开某部在线片）首开 | 14.4s / 5 条线路 | **2.1~3.5s / 9 条线路** |
| `main.m3u8`（播放清单，冷启动） | 2.26~7.31s | **0.01s**（详情页预热后） |
| 首片分片（同一分片再取） | 1.4~7.1s | **0.00~0.01s**（预热命中） |
| 搜索响应 | 2.5~4.7s，正主常被挤出前 12 | **1.0~1.9s，搜索词同名第一条** |
| 网盘线（夸克未登录时） | 白等 8.05s 再报错 | **0.03s** 直接回二维码占位 |
| 选季/选集页「播放」按钮 | `play/info` 返回 -6「文件不存在」 | **code 0，正常起播** |
| 插播广告 | 播 | **自动跳过**（魔都 3239→3185 分片、360 4814→4778、非凡 18、暴风 27） |

> 完整测试数据与日志摘录见 [`RELEASE_NOTES_v1.1.0.md`](RELEASE_NOTES_v1.1.0.md)。

---

## 🔧 改了什么（13 组，全部烘焙进源码）

### 1. 源站可用性：5 个死域名换同源镜像

官方默认源里 `cj.ffzyapi.com`、`bfzyapi.com`、`cj.lziapi.com`、`xinlangapi.com`、`caiji.dyttzyapi.com`
在本机全部表现为 **DNS 污染（解析到 `2a03:2880:…face:b00c::` 脸书地址段）+ SNI 定向 RST**，即使换真实 IP 也断流。
本版换成实测可用的同源镜像：

| 源 | 官方默认 | 本版默认（实测可用） |
|---|---|---|
| 量子 | `cj.lziapi.com` ❌ | `lzizy2.com` ✅ |
| 非凡 | `cj.ffzyapi.com` ❌ | `api.ffzyapi.com` ✅ |
| 暴风 | `bfzyapi.com` ❌ | `bfzy5.tv` ✅ |
| 电影天堂 | `caiji.dyttzyapi.com` ❌ | `dyttzy.tv` ✅ |
| 新狼 | `xinlangapi.com` ❌ | 默认关闭（不可用） |
| 光速 / 虎牙 | `guangsuapi.com` / `huyaapi.com` | 默认关闭（现被 Cloudflare 403） |

另新增实测可用源 **红牛（hongniuzy3.com）**、**魔都（mdzyapi.com）**；默认优先级按实测起播耗时排序：
量子 95 / 360 85 / 非凡 80 / 魔都 75 / 暴风 70 / 电影天堂 65 / 红牛 45 / 无尽 35 / 优酷 30。
默认启用 9 个 CMS + Dm84 动漫 + 童学儿童，共 11 个。

### 2. 二级目录「第一次点开没有任何资源，退出去再进又有了」

三个原因同时存在，逐个修掉：空聚合结果被缓存 180s（→ 空结果只缓存 20s）、
全量绑定等待 25s（→ 6s 预算 + 后台补线）、二级目录绑定被后续「瘦绑定」覆盖（→ 按可用线路数合并取优）。

### 3. 起播提速（零额外流量的几处）

- 播放清单紧凑化阈值放宽，长 URL 不再被截断后重新抓取；
- **已有新鲜清单时跳过首片验活探测**（实测这条白等 2.6s/次）；
- 网盘线单轮等待 30s → 8s；
- 线路竞速候选 6 → 4，缩短最慢线拖尾。

### 4. 起播分片预热（新增，收益最大的一处）

清单一旦就绪，立刻**并行预取前 3 个分片**进内存缓存，播放器来要时直接命中；
同一分片在途时「加入等待」而不是重复下载；等待超过 1.5s 就自己走常规取流，绝不把首帧拖长。
实测：命中分片 **0.00~0.01s**（原 1.4~7.1s），日志可见
`seg 预热完成: 缓存 N 条 / X MB（命中 M 次）`。

### 5. 搜索：相关度排序 + 提速

原版排序只有「源质量 → 健康 → 线路数」，**没有和搜索词的相关度**：搜「伟大的长征」时，
源站模糊匹配出来的《浴血荣光》《光荣与梦想》（rep 源优先级更高）会把正主挤出前 12，
表现为「主页明明有，搜索搜不到」。现改为**相关度第一优先**（原样同名 5 ＞ 规范化同名 4 ＞
前缀 3 ＞ 包含 2 ＞ 多词全含 1），并把在线聚合软超时 5.2s → 3.2s、够即返回
（响应 2.5~4.7s → 1.0~1.9s；同时消掉「连续搜索失效」——原版响应太慢会让 App 判超时后不再发后续搜索请求）。

### 6. 选季/选集页「播放」按钮 →「视频文件不存在，可能被移动或删除」

App 这几颗按钮发的载荷互不相同，原版只认其中一种：

| 按钮 | 载荷 | 官方 1.4.0 | 本版 |
|---|---|---|---|
| 媒体库选源 → 季页播放 | `fnmedia-line-season:` 季卡 guid | -6 | ✅ code 0 |
| 搜索结果/条目页 → 季页播放 | `season_guid(og,1)` 普通季卡 guid | -6 | ✅ code 0 |
| 选集页中间播放 | 只发 `item_guid`（无 media_guid） | -6 | ✅ code 0 |
| 本地库剧集 | `item_guid` 直连官方 | -6 | ✅ 反查 media_guid 后重放 |

同时修掉「请求的线路缺该集时静默换线」：现在先在该线路内向下夹取，不换到可能更慢/加密的线路。

### 7. 插播广告自动跳过

- 修正相对 URL 无 host 导致规则整条失效（魔都广告在 `play.modujx17.com`，清单里是相对路径）；
- 新增「同 CDN 短块」识别（360 的 4 段/17.6s 广告夹在正常分片中间）；
- 保留 TVBox 规则、SCTE-35、动态 DISCONTINUITY 评分、SPS 指纹四层；实测累计已剔除 182+ 段。

### 8. 网盘（PanSou / 夸克）

- 网盘虚拟线原来探活时把 `pansou://manual` 当真实 URL 去抓，必然失败 → 被判定为死线并静默换源；
  现改为「占位→踢单→302」，4K MKV 9.44GB 首字节 ~0.5s；
- 没登录任何网盘账号时**立刻**返回二维码占位（原来白等 8s）；
- 默认配置直接对齐实测可用状态：`pansou_enabled=true`、`pansou_url=http://127.0.0.1:50080`、仅夸克。

### 9. catvod 运行时改用 JDK17 重编（Dm84 动漫可用）

官方包内的 catvod jar 是 JDK21（class major 65）编译，系统 JDK17 加载报
`UnsupportedClassVersionError` → Dm84 直接不可用。本版用 JDK17 重新编译（47 个类，major 61）。

### 10. 默认配置对齐实测

`line_fastest_max=4`、`pansou_*` 如上、`direct_play_enabled=true`（分片直连，带探测、不可直连自动回落中转）、
去广告三项全开。小雅仍默认关闭（需自建服务）。

### 11. 诊断日志（只写日志，不改行为）

任何 `HTTP 200 但业务码 ≠ 0` 的 play/stream/media/item 调用记一行 `api nonok …`；
`media/range` 解析不到 guid 记 `media/range unresolved …`；播放链路未解析记 `play/play unresolved …`。
排查「文件不存在 / 播放失败」时直接
`sudo journalctl -u fnmedia-ext | grep -E "api nonok|unresolved"`。

### 12. 补丁脚本清单（与安装包内 `repo/patches/` 一一对应）

| 脚本 | 作用 |
|---|---|
| `fix-1.4.0-pansou.py` | 网盘线 占位→kick→302 |
| `fix-1.4.0-folder-bind.py` | 源搜索限并发、尊重早退 |
| `fix-1.4.0-folder-timeout.py` | 空聚合短缓存 20s |
| `fix-1.4.0-folder-enrich.py` | 快源窗口放宽、后台补线 |
| `fix-1.4.0-bind-merge.py` | 绑定合并（按线路数取优） |
| `fix-1.4.0-speed.py` | 紧凑表阈值、网盘线单轮等待、免验活 |
| `fix-1.4.0-adfilter.py` | 去广告三层修正 |
| `fix-1.4.0-play-itemguid.py` | 只有 item_guid 时的播放兼容 |
| `fix-1.4.0-play-local.py` | 本地库条目 item_guid 反查 |
| `fix-1.4.0-play-season.py` | 季卡 guid 播放兼容 |
| `fix-1.4.0-search-rank.py` | 搜索相关度排序 + 提速 |

### 13. 未做的（明确说明，避免误解）

- **不跟官方 1.4.1-beta**（原因见上）；
- 转码内嵌广告、同主机前后贴片（无分片边界的）无法识别，属已知限制；
- 字幕：官方 `subtitle/search|download` 对插件虚拟媒体返回 `code:-5 Permission Error`
  （需要 FileHash/TmdbId，插件条目不在 `item_media` 表里），属官方限制，本版未改。

---

## 🚀 安装

1. 下载 [`fnmedia-ext-1.1.0-full.fpk`](https://github.com/cjm2004/fnmedia-ext-turbo/releases/download/v1.1.0/fnmedia-ext-1.1.0-full.fpk)（约 25 MB）；
2. 飞牛 **应用中心 → 手动安装** → 选择该 fpk；
3. 安装后插件会自动接管影视入口，打开「飞牛影视」即可看到在线资源库与搜索聚合；
4. 想用网盘高清线：管理页「网盘与小雅」→ 扫码登录夸克（未登录时该线路会提示扫码）。

**校验**（可选）：

```bash
sha256sum fnmedia-ext-1.1.0-full.fpk
# 9ab6b6a0abc9ea9eaba0ff612c9085f37b2b58186d4323d309a3c97ac05823d5
```

**卸载**：应用中心卸载即可；插件的接管是可逆的（会恢复飞牛官方 socket）。

---

## ⚠️ 说明与免责

- 本项目**不是**官方产品，与飞牛（fnOS）公司及原作者无隶属关系；
- 所有在线资源均来自第三方公开采集接口，本项目**不存储、不分发**任何影视内容，仅做协议适配与聚合；
- 请遵守当地法律法规与各站点条款，仅用于个人学习与自建环境测试；
- 因使用本插件产生的任何后果由使用者自行承担。

---

## 📁 目录

```
.
├── README.md / README.en.md          # 说明（中/英）
├── CHANGELOG.md                      # 更新日志
├── RELEASE_NOTES_v1.1.0.md           # 本版发布说明（含完整实测数据）
├── RELEASE_NOTES_v1.0.1.md           # 历史发布说明
├── assets/                           # 截图与图示
└── docs/                             # 补充文档
```

发布包与校验文件请到 [Releases](https://github.com/cjm2004/fnmedia-ext-turbo/releases) 下载。
