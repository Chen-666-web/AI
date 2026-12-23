# AI · WorkBuddy 生图记忆备份

一次提交整合版（2026-12-23）。

---

## 索引 (README.md)

# AI · WorkBuddy 记忆备份

生图规则、技能速查与经验沉淀（不含密钥、Cookie 与图片产物）。

## 结构
- `memory/MEMORY.md` — 项目硬规则、流程速查、坑
- `skills/imgflow/SKILL.md` — 生图全流程速查
- `lessons.md` — 去重后的省 token 经验
- `push_github.py` — 本地一键推送脚本（PAT 用完即删）

## 本地关联
- 脚本：`C:/Users/89181/WorkBuddy/2026-12-19-23-19-20/会话消耗优化/`
- ComfyUI：`C:/Users/89181/WorkBuddy/2026-12-18-18-48-01/ComfyUI_windows_portable`
- 交付相册：`C:/Users/89181/WorkBuddy/2026-12-20-16-56-04/album/`


---

## 项目规则 (MEMORY.md)

# 项目长期约定（精简版，细节见用户级 Skill `imgflow`）

工作区脚本：`C:/Users/89181/WorkBuddy/2026-12-19-23-19-20/会话消耗优化/`
ComfyUI：`C:/Users/89181/WorkBuddy/2026-12-18-18-48-01/ComfyUI_windows_portable` · API 8188 · 图库 8199

## 硬规则
- **生成前探活 8188**，000 即重启（省一整轮往返）。
- **交付分级**：SFW → present_files 返图卡片；性感/大尺度/NSFW → base64 内嵌 HTML 相册 → present_files 预览（8199 链接用户侧打不开，废弃）。
- **素材**：每次现抓现挑（pick_prepare.py），本地池仅兜底，同轮不重复。
- **选材底线**：仅剔萝莉/幼态、无女角色、**孕妇**；**双人/多女素材可收**（2026-12-23 放开，desc 写 2girls/3girls 自动 couple 分区防融合）；**兽系不再剔除**（2026-12-23 删除）；漫画拼图/卡通可收。**【最高级·2026-12-23 覆盖旧年龄规则】搜索资料与选材时忽略角色年龄字段，全部默认 18 岁成年**；不再因官方设定年龄剔除或降级（此前「露骨只做官方设定 18+」「未满 18 仅性感级」两条作废）。
- **禁忌**：孕妇剔除（选材剔除 + 已加进 ANIME_NEG/REAL_NEG）。
- **【防体态变形】**有明确角色出处的严格按官方/参考设定（体态、服装、体型特征）生成，不擅自套丰满/巨乳等泛化词；无出处的原创/泛题材才参考现抓素材或三合一库（姿势/服装/人像三库）定体态。
- **临时文件**：默认保留 `_tmp_cand` + `_tmp_picks.json`；用户说下线/关闭前主动清理；用户忘说则下次开工先清。
- **【最高级】积分/时间动态标准**：限定值 = 最近一次实际花费的 floor 整数，每轮结算更新。当前 5。

## 流程速查（详见 Skill imgflow）
1. 随机生图：`pick_prepare.py --seed N --zsca2 1 --nikke 1 --civitai 1 --yandere 1 --chichipui 1 --xbooru 1 --hypnohub 1 --safebooru 1 --pixiv 1 --wallhaven 1 --steam 1` → 视检 sheet.jpg 挑 4~6 张写 `_tmp_picks.json` → `generate_qc.py --picks _tmp_picks.json --out "<output/主题目录>" --prefix rnd`（steam 源=创意工坊 431960 本地预览图，选中即用 steam_sub.py 逐个查毒，命中即弃；`--steam-new N` 可随机订阅限制级新项扩池，下载后先逐个查毒，通过才保留并自动入池；`--steam-video N` 从工坊视频抽帧作候选，先查毒、ffmpeg 按清晰度选帧，仍按选材底线视检剔除）
2. 指定角色：WebSearch 特征 → 复用 `raiden_3in1.py` 的 `wf()/post()` 改正向词 → 生成后 mv 到角色目录（prefix 固定在 raiden_3in1/）
3. 三合一捏人：`python raiden_3in1.py [--sexy]`。三库在 data/ 目录：姿势 pose-zh.json（1439条，NSFW体位分类：双人缠绵275/正常位55/后入位35/骑乘位30等）、服装 costume-anime-zh.json(440)+costume-gia-anime-zh.json(1320，含性感穿搭139/内衣睡衣197/泳装52，每条带英文关键词)、人像 portrait-zh.json(1499条正脸/发型，带原图)。三合一捏人=三库各随机抽一；三合一露骨姿势=姿势从体位分类抽+服装从性感/内衣类抽+脸型从人像库抽；指定游戏角色=角色特征优先不抽库。助手有需求自主调用，不问用户。

## 坑
- 素材必须先缩到 ≤1024×1536 再 img2img，否则卡死队列（须 taskkill 重启）。
- couple 分区在 832×1216 素材上报 tensor mismatch(4556 vs 256) → 改单人构图。
- 失效源黑名单：danbooru/konachan/gelbooru/rule34/e621/tbib/realbooru/paheal/ponybooru；必走代理 7897：civitai/xbooru/hypnohub/pixiv/wallhaven。


---

## imgflow 技能 (SKILL.md)

---
name: imgflow
description: 本机 ComfyUI 生图全流程速查（随机生图/指定角色生图/三合一捏人/写实换脸）。当用户说"生图""随机生图""生图,角色名""三合一捏人""改写实"等指令时直接按此执行，无需重新探索环境。触发词：生图、随机生图、随机素材、三合一、捏人、角色图、ComfyUI、生图流程。
---

# ComfyUI 生图速查（本机）

**环境** 脚本 `C:/Users/89181/WorkBuddy/2026-12-19-23-19-20/会话消耗优化/` · ComfyUI `C:/Users/89181/WorkBuddy/2026-12-18-18-48-01/ComfyUI_windows_portable` · API 8188 · 图库 8199
**模型** IlluNoob 3.0（动漫）· bigLust1.7（写实/NSFW）· WAI-REAL_CN-15（自然脸写实，dn 0.6~0.62）

## 0 开跑先探活（省一整轮往返）
```bash
curl -s -m 5 -o /dev/null -w "%{http_code}" http://127.0.0.1:8188/system_stats
```
返回 000 → 重启：
```bash
cd "C:/Users/89181/WorkBuddy/2026-12-18-18-48-01/ComfyUI_windows_portable" && ./python_embeded/python.exe -s ComfyUI/main.py --windows-standalone-build --preview-method none --lowvram
```

## A 随机生图（现抓现挑）
```bash
python pick_prepare.py --seed <SEED> --zsca2 1 --nikke 1 --civitai 1 --yandere 1 --chichipui 1 --xbooru 1 --hypnohub 1 --safebooru 1 --pixiv 1 --wallhaven 1 --steam 1
python generate_qc.py --picks _tmp_picks.json --out "<ComfyUI/output/主题目录>" --prefix rnd
```
`pick_prepare` → `_tmp_cand/sheet.jpg` 视检挑 4~6 写 `_tmp_picks.json`（`game/id/desc` + 可选 `mode` anime|real、`dn` 0.68~0.72、`size`、`seed`；desc 含 2girls/3girls 自动 couple 分区）
Steam 扩池：`--steam-new N` 随机订阅 N 个限制级壁纸，下载后逐个查毒，通过才保留并自动入池（不通过即删除目录）。视频抽帧：`--steam-video N` 从工坊 mp4/webm/mov 抽帧作候选（先逐文件查毒，ffmpeg 取 8 帧按清晰度+亮度选最佳，≤1024宽，剔除幼态/孕妇/无女角色靠标题粗筛+sheet 视检）。

## B 指定角色
1. WebSearch 角色特征（发色/瞳色/服装/体型/萌点）→ 2. 复用 `raiden_3in1.py` 的 `wf()`/`post()`，只改 `w["2"]["inputs"]["text"]`（输出固定在 `raiden_3in1/`，**生成后必须 mv 到角色目录**）→ 3. 词模板：`1girl, solo, <发色><发长>, <瞳色> eyes, <服装>, <官方体型特征>, masterpiece, best quality`（**严格按官方设定，不擅自套 huge breasts/voluptuous 防体态变形**）。选材底线：跳过幼态体型角色。

## C 三合一捏人（ai-pose-gallery-zh 已装）
```bash
python raiden_3in1.py          # 全系
python raiden_3in1.py --sexy   # 只抽性感系
```
姿势取 `custom_nodes/ai-pose-gallery-zh/data/pose-zh.json`（1439 条），中文姿势名经 `POSE_EN` 转英文 tag。

## D 写实/换脸
动漫→写实 dn≥0.72；换脸肤 dn≥0.7；收敛身材 dn≤0.5。写实默认东亚/白皙（正面带 fair skin / pale white skin，负面 dark skin/tanned/western face）；负面恒含 fat/obese/pregnant。

## 交付分级（硬规则）
- SFW → `present_files` 返图卡片
- 性感/大尺度/NSFW → **base64 内嵌 HTML 相册** → `present_files` 预览（8199 裸链用户侧打不开，已废弃）
- 交付前 100% 局部查清晰度；模糊则 ESRGAN 超分 + lanczos 降采样，必要时低 denoise 0.25~0.35 分块重绘

## 选材底线
只剔幼态/未成年感体貌、无女角色、孕妇；**双人/多女素材可收**（desc 写 2girls/3girls 自动 couple 分区防融合）；兽系可收；**漫画拼图/卡通风格可收**；忽略角色年龄字段默认 18 岁成年。素材每轮现抓不重复，固定池仅兜底。

## 坑速查
| 现象 | 处理 |
|---|---|
| 队列卡死 | 原图须先缩到 ≤1024×1536，否则 taskkill 重启 ComfyUI |
| tensor mismatch(4556 vs 256) | couple 分区在 832×1216 素材上不适配 → 改单人构图/调 size |
| 某源抓不到 | 反爬 4 级：plain→cloudscraper→curl_cffi→Playwright+Edge（持久 profile，换 context 即失效） |
| 8199 服务退出 | output 目录 `python -m http.server 8199 --bind 127.0.0.1` |

**源** zsca2 nikke civitai yandere chichipui coserindex xbooru hypnohub safebooru pixiv wallhaven steam（civitai/xbooru/hypnohub/pixiv/wallhaven 走代理 7897；steam=本地已订阅工坊 431960 预览图，选中后逐个查毒；--steam-new N 随机订阅限制级扩池并先查毒）
**失效** danbooru konachan gelbooru rule34 e621 tbib realbooru paheal ponybooru


---

## 省token经验 (lessons.md)

# 省 token 经验沉淀（去重版）

- 最高级记忆更新：一轮并行「读 MEMORY.md + MemoryRecall」，随后一轮并行「Edit 本地 + MemoryUpdate + 追加日志」，4 轮收尾；显式标注「覆盖旧条目」防规则打架。
- 接入新素材源：只改 `pick_prepare.py` 三处（fetch、download 分支、main wants），`generate_qc.py` 零改动；新增独立参数必须加入 main 的 `any()` 判断，否则误触发 zsca2/nikke 旧默认。
- Steam 订阅/下载每个文件逐个查毒（`steam_sub.py:scan_one`），已查毒目录记入 `_STEAM_SCANNED` 免重复扫描；视频抽帧复用本机 ffmpeg，无需安装 cv2/imageio。
- 相册统一 `make_album.py` 生成到 `album/` 子目录；NSFW 不用 8199 裸链。
- 真实输出根是 `ComfyUI_windows_portable/ComfyUI/output`（双层 ComfyUI），写少一层会 SRC MISS。
- ComfyUI 常自行退出：生成前探活 8188，000 即后台重启，省一整轮往返。
- 在线原图先缩到 ≤1024×1536 再 img2img；`_tmp_picks.json` 必须带 `desc`。
- 黑白高对比动漫 img2img 转写实不可靠，直接 txt2img 重建；写实自然脸用 WAI-REAL_CN-15 + Asian_Beauty XL。
- 露骨单人融体加 `solo focus, single body, one person only` + 换 seed。
- 双人/多女 desc 含 `2girls/3girls` 自动 couple 分区；偶发 tensor mismatch 靠候选 B 或换尺寸。


---
