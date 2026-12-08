# assets_raw — 素材源目录

本目录是 AI 生成素材的「源」，`assets/` 是切图/压缩后的「产物」。

## images 源图（2026-12-08 起纳入版本控制）

历史沿革：
- 2026-10-15 曾将 `assets_raw/images/`（805 张源图 + raw 原始捕获，约 276 MB）整体外迁到
  `~/AssetsLibrary/qxiuxian-raw/images/` 以给仓库瘦身。
- 2026-12-08 因本地工作目录即将清理，**当前 `assets_raw/images/` 内的 109 个文件（约 21 MB，
  多为 10-19～10-21 迁移后新生成、外部库中并不存在）已重新纳入 git 版本控制**，双端推送。

说明：
- 运行时零引用：Godot 只加载 `assets/art/` 产物，`assets_raw/.gdignore` 让引擎忽略本目录。
- 工具脚本（`tools/reexport_all_icons_128.py` 等重切图脚本）读的是本目录路径，直接可用。
- 新生成的素材照旧先落 `assets_raw/images/`，切片产物进 `assets/art/`。
- 早期 805 张历史源图仍在 `~/AssetsLibrary/qxiuxian-raw/images/`（未入仓库）。

## 仍留在仓库的源

- `images/` — 当前在用的源图（21 MB，2026-12-08 入库）
- `fonts/` — 全量字体源 MiSans woff2（9.6 MB，2026-12-08 入库；`fonts/` 下另有子集版供运行时引用）
- `music/` — 原始 BGM 源 mp3（17 MB，2026-12-08 入库；`assets/audio/` 另有 128k 压缩版供运行时）
- `style/` — 画风锚图与 STYLE.md（media-gen 技能路径强依赖，3.6 MB）
- `sfx/` — bake_sfx.py 的音效源（2.4 MB）
- `tutorial_shots/` — 教程截图源（876 KB）
- `voice/` — 语音源（308 KB）
- `manifest.jsonl` — 素材台账（480 KB，新增素材仍须补记）
