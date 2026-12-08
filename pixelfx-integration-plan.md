# pixelfx 特效库接入计划

> 供执行 Agent（含并行子 Agent）按任务卡实施。**开工前必读 `AGENTS.md`**，本文件只补特效侧补充约束，不重复项目规范。
> 调研快照：`patch-gg/pixelfx` **v0.3.0**（`package.json` version=0.3.0），本地 zip `sha256=64ba774ac893a8d8…`，解包参考目录 `/tmp/pixelfx-probe/pixelfx-main`（**只读参考，不入仓**）。
> 相关旧文档：[vfx-optimization-plan.md](vfx-optimization-plan.md)（上一轮特效通刷，已全 ✅）、[progress.md](progress.md)（进度真话源）。
>
> **执行前先看两节**：§8 三项已拍板的技术决策、**§9 游戏内逐件替换总表**（天罚/雷电/近战/掉宝…全部逐件列明换什么、怎么换、什么优先级）。

---

## 0. 结论摘要（先看这段）

**能用，且性价比很高。** 但用法不是「把 JS 搬进 Godot」，而是**离线导出 sprite sheet + 帧元数据，Godot 端池化播放**。

| 维度 | 结论 |
|---|---|
| 许可 | MIT（代码 + 效果，商用可）。仓库自带 Patch Pixel 字体**不在** MIT 内 → 本项目不使用该字体 |
| 供给量 | 244 个效果 / 21 类；其中 **171 个无角色**可直接用，73 个带灰色假人需筛掉或 `--no-actor` |
| 获取方式 | `node tools/render.mjs <id> --sheet --no-actor --out DIR` 输出透明 PNG 网格 + Aseprite 风格 JSON（帧矩形/时长/pivot/fps/loop） |
| 尺度 | 本项目实体视觉尺寸 ≈ 90~120px（192px 格 × 0.63 @zoom1.1）；pixelfx 命中类 112×80、暴击 216×136、AoE 200~288px → **量级一致，1:1 或 0.6~1.0 缩放即可** |
| 风格 | pixelfx = 「死亡细胞式颗粒 + 光通道」，与本项目风格北极星（战斗层偏死亡细胞）同源，不需要换风格 |
| 最大收益点 | 命中/暴击/近战弧光/元素锥/落雷/AoE 落点/拾取开匣/界碑仪式 —— 即「已有程序化特效的同类件」全部可被替换或叠加增益 |
| 最大风险 | ① 假人角色污染画面 ② 长演出帧数爆炸（flame-pillar 151 帧 = raw 27MB VRAM）③ HDR 起辉不自动生效 ④ Android `gl_compatibility` 的 glow 表现与桌面不一致 ⑤ pivot→offset 一定不能忘 |

**五个必须处理的坑（写进验收）**

1. **假人角色**：`meta.actor == 2` 的效果会画出灰色小人（`actor` 字段见 `src/fx/*/*.js`），必须 `--no-actor` 或直接选用无角色效果。带角色效果若只取「灵光/地面/光柱」段，要在导出配置里裁帧裁区域，并目检确认没有残留肢体像素。
2. **帧数与显存**：效果动辄 90~151 帧、30fps。必须做 **30→20fps 抽稀 + 去空帧 + 透明边裁剪 + 单效果帧数上限**，并按第 7 节预算验收，否则安卓包体与 VRAM 失控。
3. **HDR 起辉**：pixelfx 的 light 通道已烘焙进 PNG（分量 ≤1.0），**不会**自动触发项目 `glow_hdr_threshold=1.0`。要么加 HDR 提亮 shader（推荐，走 `GameStyle.FX_HDR` 同一通道），要么接受「烘焙发光」的 LDR 表现。
4. **Android 双档**：桌面 Forward+ 与 Android `gl_compatibility` 的 glow/HDR 表现不同，必须给「高/低档」并真机验收（不得只在 headless/桌面下结论）。
5. **锚点**：sheet JSON 的 `meta.pixelfx.pivot` 就是该效果的**命中/落地锚点**，必须换算成 `Sprite2D.offset = pivot - frameSize/2`，否则特效整体偏半个图。

---

## 1. 素材库事实核查

### 1.1 目录与导出接口（已实测）

```
src/fx/<category>/<name>.js     每个效果一个文件，导出 meta{name,size,origin,duration,loop,fps,actor,options}
tools/render.mjs                CLI：--sheet（PNG+JSON）/ --gif / --mp4 / --all / --no-actor / --fps N / --opts '{"palette":[...]}' / --out DIR
tools/sheets.mjs                整库批量导出
```

实测命令（本机 node v22 可用，`npm install` 只装 esbuild，render 不依赖它）：

```bash
node tools/render.mjs impacts/hit-spark --sheet --no-actor --out /tmp/pixelfx-out
```

产物：`<id>.png`（帧网格，透明背景，light 通道已叠加）、`<id>.json`（`frames[]` 含 `frame{x,y,w,h}`/`duration`；`meta.pixelfx` 含 `fps/loop/frames/frameSize/pivot/columns`）。

**调色板可覆盖**：`--opts '{"palette":[暗→亮 6~8 档 hex]}'`，同一个效果能出火/水/木/金/土/雷多套配色 → 直接对应本项目 `GameStyle.FX_HDR_*` 五行色。

### 1.2 可用池筛选（脚本已跑）

- 全部 244 个；**无角色 171 个**（可直接用）；**带角色 73 个**（`actor:2`，含 `melee/*`、`holy/heal`、`status/*`、`spawn/disintegrate` 等，需 `--no-actor` 或只取片段）。
- **`status/*` 全部是 onBody（画在假人身上）**：本项目敌人是自有精灵，无法复用 → 整类放弃（异常状态继续用现有 `FxParticlePool.BURN_AURA/POISON_AURA/CHILL_AURA`）。

### 1.3 实测尺寸/帧数/显存（抽样，决定抽稀与预算）

| 效果 | frameSize | 帧数 | 抽稀后建议 | PNG | raw VRAM |
|---|---|---|---|---|---|
| `impacts/hit-spark` | 136×80 | 16 | 16 | 21KB | 0.7MB |
| `impacts/crit-hit` | 216×136 | 28 | 20 | 136KB | 3.2MB |
| `melee/sword-slash` | 136×104 | 24 | 18 | 57KB | 1.3MB |
| `lightning/zap-hit` | 144×112 | 28 | 20 | 97KB | 1.8MB |
| `fire/fire-breath` | 160×116 | 45 | 30（loop） | 669KB | 3.3MB |
| `arcane/arcane-beam` | 264×100 | 36 | 24（loop） | 444KB | 3.7MB |
| `lightning/thunderclap` | 288×156 | 58 | 30 | 400KB | 10.2MB |
| `explosions/plasma-explosion` | 224×200 | 52 | 30 | 397KB | 9.1MB |
| `spawn/spawn-portal` | 208×150 | 115 | 36 | 1.1MB | 14.0MB |
| `nature/earth-spike` | 272×150 | 103 | 36 | 460KB | 16.4MB |
| `fire/flame-pillar` | 184×256 | 151 | 36 | 1.8MB | 27.8MB |
| `arcane/rune-circle` | 136×100 | 120 | 40（loop） | 1.2MB | 6.4MB |

结论：**≤30 帧的命中/近战/AoE 类可以直接用；≥60 帧的长演出必须抽稀+裁帧+上限封顶**，否则单效果就吃掉 1/4 显存预算。

### 1.4 与项目现状的接口对齐

| 项目现状 | 接 pixelfx 的方式 |
|---|---|
| 实体用 `AnimatedSprite2D` + 运行时构建 `SpriteFrames`（`Player._setup_sprite_frames` / `EnemyBase` 同款，192px 格 ×0.63） | 特效复用同一套：导出时生成 `SpriteFrames` `.tres`（AtlasTexture 指向 sheet PNG），池里 `AnimatedSprite2D.sprite_frames = 预载资源` |
| `assets/art/` 是产物，源图外迁；`tools/*.py` 切片 | 新增 `assets/art/fx_pixelfx/` 作为产物目录，新增 `tools/export_pixelfx.py` 作为管线 |
| `GameStyle.FX_HDR_*` 是唯一特效色入口 | pixelfx `palette` 覆盖必须引用同一组色（`FxSheetData` 单一真话源，导出器与运行时读同一份表） |
| `FxParticlePool`（粒子池，API 已冻结）+ `JuiceEffect`（动态绘制池）+ `FxBudget`（帧限流闸） | 新增 `FxFlipbookPool` 同级兄弟（贴图帧池），共用 `FxBudget` 闸位风格；**不改 `FxParticlePool`** |
| `GlowChannelCheck` 已存在（起辉通道判据） | HDR 提亮方案必须过它 |
| `tests/PerfProbe.tscn`、`tests/FxPreview.tscn`（非判据目检） | 新增 `tests/PixelfxPreview.tscn` 非判据目检台 |

---

## 2. 接入架构（决策已定，执行照做）

### 2.1 数据流

```
tools/pixelfx/**                     vendored pixelfx（MIT，pin v0.3.0，去 gallery/fonts）
tools/pixelfx_manifest.json          导出配置：id → {out_name, palette_key, fps, frame_from/to, max_frames, loop, scale, anchor_mode}
scripts/systems/FxSheetData.gd       运行时读同一份配置（id → scale/anchor/loop/发光档），与导出器同源
tools/export_pixelfx.py              调 node render.mjs --sheet → 后处理（裁空帧/抽稀/裁透明边）→ 落 assets/art/fx_pixelfx/*.png + *.tres
assets/art/fx_pixelfx/               产物（PNG sheet + SpriteFrames .tres）
scripts/systems/FxFlipbookPool.gd    池化播放器（唯一播放入口，挂 Main，非 autoload）
```

- **锚点**：`Sprite2D.offset = pivot - frameSize/2`（导出器把 pivot 写进 `.tres` 的每个 `AtlasTexture` 无位置概念，故 offset 由 `FxSheetData` 按 id 下发一次性设置）。
- **朝向**：pixelfx 方向性效果统一朝右；`FxFlipbookPool.play(..., dir)` 内部用 `flip_h` 镜像（不要用 `scale.x = -1`，会破坏 `offset` 语义）。
- **缩放**：只在 `FxSheetData.scale` 配置，禁止调用点写死。
- **`.tres` vs 运行时构建**：优先 `.tres`（资源必然进包，`.json` 有被导出过滤掉的风险）；若 `.tres` 文本生成不可靠，退路是运行时由 PNG+JSON 构建 `SpriteFrames`（同 `Player._setup_sprite_frames` 套路），二者只选一条，落地时在任务卡验收里写清。

### 2.2 发光策略（双档）

- **高档（桌面 Forward+）**：`assets/shaders/fx_sprite_hdr.gdshader`（新建）——按亮度阈值把像素提到 >1.0 触发项目 glow，阈值/增益取 `GameStyle.FX_HDR` 同源常量；`CanvasItemMaterial` 统一挂 `FxFlipbookPool`。
- **低档（Android `gl_compatibility` / 设置项关闭）**：只用烘焙亮部 + `modulate`，不依赖 HDR 通道。
- **不新增灯**：全部走 `FxBudget` 现有灯预算（`FxParticlePool`/`BladeProjectile` 名额），sheet 特效一律不挂 `PointLight2D`。

### 2.3 池化与限流

- `FxFlipbookPool`：预实例化 N 个 `AnimatedSprite2D`（建议 16，硬顶 24），`play()` 取用/播完归还；同物理帧闸 `FxBudget.FRAME_BUDGET_FLIPBOOK`（新增，建议 ≤3），**同一帧同位置重叠请求直接丢弃**（宁缺勿糊，沿用历史教训）。
- 一次 `play()` 只播一个动画；loop 类（火锥/光束/毒潭）用「持有句柄 + 位置跟随」模式，由宿主 20Hz 更新位置（沿用 `VisualRate` 节流约定）。
- `z_index` 与 `FxParticlePool` 同级（35，HUD 之下）；地面类效果（毒潭/地裂/法阵）单独一个地面档（低于角色）。

### 2.4 铁律（不得违反）

1. **画多大 == 判多大**：sheet 特效只做装饰，不得超出判定几何（火锥/毒潭/AoE 圈），**不得用来暗示更大的打击范围**。
2. 不遮伤害跳字（跳字层级在特效之上，目检确认）。
3. 演出类随机若用 `GameManager.rng` 会挪动判定随机序列 → sheet 播放**不使用玩法 RNG**（播放相位用 `instance_id`/本地 RNG）。
4. 池化实体进出树必须三件套同拍（在树 / 登记表 / 组），休眠体不得留在场上。

---

## 3. P0 基础设施（**串行，1 个 Agent 依次做完**，全 ✅ 后才开并行车道）

### T-0.1 vendored pixelfx（pin 0.3.0）

- **占用**：`tools/pixelfx/**`（新建）、`tools/pixelfx/LICENSE`、`tools/pixelfx/NOTICE.md`
- **做法**：把 v0.3.0 的 `src/`、`tools/`、`package.json` 复制进 `tools/pixelfx/`，**删除 `gallery/`、`fonts/`、`.git`**；`NOTICE.md` 写明来源仓库、版本、MIT 许可、上游署名（Patch / Hugo Duprez / Hollow Crown 的 MIT 部分），并注明「Patch Pixel 字体未随附」。
- **验收**：`node tools/pixelfx/tools/render.mjs impacts/hit-spark --sheet --no-actor --out /tmp/px` 能出 PNG+JSON；仓库无 repo 外多余体积（`du -sh tools/pixelfx` 记录进 CHANGELOG）。

### T-0.2 导出管线 `tools/export_pixelfx.py`

- **占用**：`tools/export_pixelfx.py`（新建）、`tools/pixelfx_manifest.json`（新建）、`assets/art/fx_pixelfx/**`（产物）
- **做法**：
  - manifest 一行一个 effects：`id / out_name / palette_key / fps / max_frames / head_trim / tail_trim / loop / scale / anchor / hdr`
  - 调 `node tools/pixelfx/tools/render.mjs <id> --sheet --no-actor --fps <fps> --opts '{"palette":[...]}'`（palette 由 `palette_key` 查 `FxSheetData` 同源表）
  - 后处理：① 去掉全透明帧 ② 按剩余帧统一裁剪透明边（重算 pivot）③ 超 `max_frames` 均匀抽稀（保头尾）④ 输出 `*.png` + `*.tres`（`SpriteFrames`，`AtlasTexture` 指向 sheet 的 rect）
  - 幂等：产物带 `# generated by tools/export_pixelfx.py` 头注释；重跑不产生脏 diff
- **验收**：跑一次全量导出，打印「效果数 / 总帧数 / 总 VRAM 估算 / 单效果最大 VRAM」表；产物在 Godot 编辑器扫描后无导入报错。

### T-0.3 `FxSheetData.gd` 配置表（单一真话源）

- **占用**：`scripts/systems/FxSheetData.gd`（新建，`extends RefCounted`，static 纯类，与 `FxBudget` 同目录同风格）
- **内容**：`EFFECTS := { "hit_spark": {"sheet":"fx_pixelfx/impacts_hit_spark", "scale":0.45, "anchor":"center", "loop":false, "hdr":true, "element":"core"}, … }`；`PALETTES` 直接引用 `GameStyle.FX_HDR_*` 的 LDR 近似色（PNG 只能存 ≤1.0）。提供类型名 → 飞行方向对面 `FLIP_FACING` 标记（哪些效果天生朝右）。
- **验收**：`UnitRunner` 过；导出器读同一份表（表键与 manifest 键一致性可由脚本断言）。

### T-0.4 `FxFlipbookPool.gd` 贴图帧池

- **占用**：`scripts/systems/FxFlipbookPool.gd`（新建）、`scenes/main/Main.tscn` + `scripts/main/Main.gd`（挂池，**热区，串行登记**）
- **做法**：
  - `class_name FxFlipbookPool extends Node2D`；预载 `FxSheetData.EFFECTS` 全部 `SpriteFrames`（或首用懒载 + `CombatPrewarm` 接入预热）
  - API：`static func play(id: StringName, pos: Vector2, opts := {}) -> FxFlipbookPool`（opts：`dir` 是否镜像、`scale_mult`、`modulate`、`follow` 跟随节点、`destroy_on_finish`）；loop 类返回句柄，宿主可 `move_to(pos)`
  - 帧闸：静态帧计数 + `FxBudget.FRAME_BUDGET_FLIPBOOK`
  - `z_index` 35；地面档另一个常量（低于角色，供毒潭/法阵）
  - `clear_cache()` 供测试（照抄 `FxParticlePool`）
- **验收**：`python3 tools/run_test.py --core`；`PerfProbe` 帧耗不回退；新增 class_name 后先跑 `$G --headless --path . --editor --quit`；`tests/PixelfxPreview` 能播。

### T-0.5 HDR 提亮 shader + 双档开关

- **占用**：`assets/shaders/fx_sprite_hdr.gdshader`（新建）、`scripts/systems/FxFlipbookPool.gd`（材质挂载）、`scripts/autoload/SettingsManager.gd`（若加设置项，串行文件登记）
- **做法**：亮度阈值提亮（`rgb *= 1.0 + smoothstep(lo,hi,luma) * boost`），boost 取 `GameStyle` 常量；低档 = 不挂该材质。
- **验收**：`GlowChannelCheck` 过；桌面目检「亮部起辉、暗部不起雾」；Android 真机/低档目检记录（真机不可得时，在 CHANGELOG 明写未验证）。

### T-0.6 目检台 `tests/PixelfxPreview.tscn`

- **占用**：`tests/PixelfxPreview.tscn` + `tests/pixelfx_preview.gd`（新建）
- **做法**：网格铺开全部已接入效果（每格标 id + 帧数 + scale），第 N 帧自动截图 `/tmp/pixelfx_preview.png` 后退出；**非判据**，不加 headless。
- **验收**：出一张总览图，能被人类一眼判定「有没有假人/有没有偏半个图/有没有糊」。

### T-0.7 协作登记

- **占用**：`progress.md`（新开一节「pixelfx 接入」任务表）、`CHANGELOG.md`（追加）
- **做法**：把第 4 节车道拆成登记表（照抄 `progress.md` 既有列：ID/任务/状态/认领/占用文件/依赖/验收/完成记录），并写明共享串行文件（`BladeProjectile.gd` / `EnemyBase.gd` / `Player.gd` / `Main.tscn` / `GameStyle.gd` / `SettingsManager.gd`）。

---

## 4. 并行车道（P0 完成后开闸，3~4 车道同时跑）

**并行规则**：每车道独占「占用文件」列；跨车道共享文件按 `progress.md` 串行登记，改前 `git status --short` 确认无占用。每车道收尾必跑 `--core` + 本车道专项 Check + 目检。

### Lane A｜打击反馈层（收益最快，建议第一波）

| 项 | 内容 |
|---|---|
| 效果 | `impacts/hit-spark`（普攻火花）、`impacts/crit-hit`（暴击）、`impacts/parry`（格挡/盾反）、`impacts/bullet-impact`（远程命中）、`impacts/ricochet`（跳弹，可选） |
| 接入点 | `FxParticlePool.weapon_hit_spark` 同源调用点（`BladeProjectile.gd` 命中回调）；暴击加档接 `DamageNumber` 暴击分支 |
| 占用 | `scripts/weapons/BladeProjectile.gd`（第二冲突区，串行）、`scripts/systems/DamageNumber.gd`（如需）、`scripts/systems/FxSheetData.gd`（追加条目，串行 edit） |
| 做法 | 命中点播 `play("hit_spark", hit_pos, {dir})`，scale ≈0.4；暴击换 `crit_hit` + FX_HDR_CRIT 调制；与既有粒子火花**二选一或降配**（同帧同点不得叠两层，目检定） |
| 验收 | `HitFxVisibilityCheck`、`WeaponPerHitCheck`、`EliteHitSparkCheck`、`GlowChannelCheck`、`PerfProbe`、`--core` + 目检（火花贴命中点、不糊屏） |

### Lane B｜近战弧光层

| 项 | 内容 |
|---|---|
| 效果 | `melee/sword-slash`、`double-slash`、`spin-slash`、`heavy-cleave`、`spear-sweep`、`thrust`、`uppercut`、`scythe-reap`、`hammer-smash` |
| 接入点 | `WeaponArcRenderer.gd`（**判定几何不动**，只叠加一层 sheet 弧光） |
| 占用 | `scripts/weapons/WeaponArcRenderer.gd`、`scripts/weapons/handlers/MeleeHandler.gd`（如需） |
| 做法 | 按 `ArcMode`/元素选片；sheet 弧光用 `modulate` 接五行色；缩放 ≤ 判定弧半径；**外缘不得超过判定弧** |
| 验收 | `WeaponAimCheck`、`MeleeLungeCheck` + 目检（对照 `tests/FxPreview.tscn` 上排） |

### Lane C｜元素锥 / 光束层

| 项 | 内容 |
|---|---|
| 效果 | `fire/fire-breath`、`ice/frost-breath`、`arcane/arcane-beam`（loop）、`water/water-jet`（可选） |
| 接入点 | `FlameConeRenderer.gd`、`BeamRenderer.gd`（loop 类用 `follow` 句柄 + 20Hz 更新） |
| 占用 | `scripts/weapons/FlameConeRenderer.gd`、`scripts/weapons/BeamRenderer.gd` |
| 做法 | 锥体 sheet 贴判定锥内、锥口对齐武器口；光束 sheet 横向平铺/拉伸到实际束长（不要等比放大导致变粗）；叠在现有矢量判定层之上 |
| 验收 | `BeamConeCheck`、`PerfProbe`、`GlowChannelCheck` + 目检（对照 `tests/inspect/vfx_flame_cone_closeup.png`、`vfx_beam_closeup.png`） |

### Lane D｜弹丸层

| 项 | 内容 |
|---|---|
| 效果 | `projectiles/plasma-shot`、`laser-bolt`、`energy-disc`、`magic-missile`、`bullet-tracer`、`arrow` |
| 接入点 | `ProceduralProjectileRenderer.gd`、`ProjectileTrail.gd` |
| 占用 | `scripts/weapons/ProceduralProjectileRenderer.gd`、`scripts/weapons/ProjectileTrail.gd` |
| 做法 | loop 帧做「头部滚动」表现（按飞行方向旋转/镜像）；**不给弹丸加灯**（`BladeProjectile` 常驻 6 灯已满） |
| 验收 | `WeaponPerHitCheck`、`ProjectileProbe`、`--core` + `tests/BulletPreview.tscn` 目检 |

### Lane E｜雷系层

| 项 | 内容 |
|---|---|
| 效果 | `lightning/lightning-strike`（落雷）、`thunderclap`（雷爆环）、`zap-hit`（触及电击）、`chain-lightning`（链电，带角色需裁片段） |
| 接入点 | `LightningBolt.gd`、`ThunderBurst.gd`、`ChainLightning.gd` |
| 占用 | `scripts/weapons/LightningBolt.gd`、`scripts/weapons/ThunderBurst.gd`、`scripts/weapons/ChainLightning.gd` |
| 做法 | 落雷取代/叠加现有天际柱；`chain-lightning` 只取电链与落地爆点片段（裁掉假人区），保留现有链电连线 |
| 验收 | `ThunderCheck`、`SuperVfxCheck`、`GlowChannelCheck`、`--core` + 目检 |

### Lane F｜AoE / 九形态落点层

| 项 | 内容 |
|---|---|
| 效果 | `explosions/plasma-explosion`、`ice/frost-nova`、`nature/earth-spike`、`nature/thorns`、`ice/ice-spikes`、`fire/flame-pillar`、`fire/meteor`、`fire/fire-ring`、`holy/smite`、`shadow/dark-explosion`、`holy/heal-aoe`、`explosions/implosion` |
| 接入点 | `BurstKindFx.gd`（九形态）、`ExplosionFx.gd`、`ArrowRain.gd`、`StarAuraFx.gd` |
| 占用 | `scripts/weapons/BurstKindFx.gd`、`scripts/weapons/ExplosionFx.gd`、`scripts/weapons/ArrowRain.gd` |
| 做法 | 九形态逐个「换皮或叠层」；长演出（earth-spike 103 帧 / flame-pillar 151 帧）必须抽稀到 ≤36 帧；地面类走地面 z 档 |
| 验收 | `SuperVfxCheck`、`BalanceSimCheck`（判定未动）、`PerfProbe`、`--core` + 九形态逐个出图目检 |

### Lane G｜掉落 / 拾取 / 开匣层

| 项 | 内容 |
|---|---|
| 效果 | `pickups/collect-burst`、`loot-beam`、`gem-spin`、`coin-spin`、`crystal-shard`、`heart-pickup`、`xp-orb`、`power-star`、`chest-open` |
| 接入点 | `AstralGem.gd`（灵珠/灵石）、`ItemDropEntity.gd`、`scripts/entities/procedural_loot/*`、`SpiritChest.gd` / `ChestBurstFx.gd` |
| 占用 | `scripts/entities/AstralGem.gd`、`scripts/entities/ItemDropEntity.gd`、`scripts/entities/procedural_loot/**`、`scripts/entities/SpiritChest.gd`、`scripts/entities/ChestBurstFx.gd` |
| 做法 | 掉落物静止态用 loop（gem-spin/xp-orb），拾取瞬间用 `collect-burst`；`loot-beam` 用于稀有掉落光柱；开匣用 `chest-open` 但**不得替换现有开匣判定与掉落表** |
| 验收 | `ChestEconomyCheck`、`ChestDrawCheck`（如有）、`HealOrbCheck`、`--core` + `ChestBurstPreview`/`LootAndMapPreview` 目检 |

### Lane H｜敌人死亡 / 生成 / 地面异常

| 项 | 内容 |
|---|---|
| 效果 | `spawn/spawn-portal`（生成预警）、`spawn/summon-rise`（Boss/精英登场）、`spawn/poof`（小怪消失，可选）、`nature/poison-cloud`、`nature/toxic-puddle`、`shadow/hex-sigil`、`nature/acid-splash` |
| 接入点 | `EnemyBase.gd`（**热区串行**，仅接入点一行）、`SpawnIndicator.gd`、`PoisonPool.gd`、`scripts/entities/enemy_death/*` |
| 占用 | `scripts/entities/EnemyBase.gd`（串行）、`scripts/entities/SpawnIndicator.gd`、`scripts/entities/PoisonPool.gd` |
| 做法 | 生成预警用 `spawn-portal` 地面段（裁掉顶部喷发）；毒潭 loop 贴 `PoisonPool` 判定半径（画多大==判多大）；**不给小怪接 actor 系死亡效果**（`spawn/disintegrate/dissolve-burn` 是画在假人身上的，本项目已有 dissolve shader，不重复） |
| 验收 | `KillKnockbackCheck`、`EarlyClearCheck`、`PoisonPoolCheck`、`EnemyNewMechanicsCheck`、`AtlasSkipCheck`、`--core` + 目检 |

### Lane I｜场景 / 仪式 / 氛围

| 项 | 内容 |
|---|---|
| 效果 | `arcane/magic-circle-cast`、`arcane/rune-circle`、`holy/holy-pillar`、`holy/sunburst`、`fire/torch`、`fire/brazier`、`fire/campfire`、`fire/spirit-flame`、`weather/fireflies`（裁短循环） |
| 接入点 | `BlessingObelisk.gd`（界碑充能/激活）、`ArenaVisualLayer.gd`（法阵/结界）、`BeyondBoundaryLayer.gd`（场外氛围）、`GroundDecal` 相关 |
| 占用 | `scripts/entities/BlessingObelisk.gd`、`scripts/entities/ArenaVisualLayer.gd`、`scripts/entities/BeyondBoundaryLayer.gd` |
| 做法 | 界碑充能 loop 用 `rune-circle`、激活瞬发用 `magic-circle-cast`（118 帧 → 抽稀 ≤40）；火把/篝火贴场景装饰物；`weather/fireflies` 需裁成 ≤60 帧短循环并默认低强度（性能闸） |
| 验收 | `ObeliskChargeReadoutCheck`、`ObeliskWaveCycleCheck`、`BakedDecorCheck`、`PerfProbe`、`--core` + `Obelisk*Preview` 目检 |

### Lane J｜玩家技能 / 位移

| 项 | 内容 |
|---|---|
| 效果 | `holy/heal`（治疗，actor 需 `--no-actor` 只取灵光/花瓣段）、`shadow/blink-out` + `arcane/blink-in`（瞬身/闪避残影）、`scifi/teleporter-pad`（可选，聚灵阵脚底） |
| 接入点 | `PlayerSkillVfx.gd`、`scripts/entities/player_skills/*`、`Player.gd`（**热区串行**） |
| 占用 | `scripts/entities/PlayerSkillVfx.gd`、`scripts/entities/player_skills/**`、`scripts/entities/Player.gd`（串行） |
| 做法 | 治疗接 `holy/heal` 的灵光/花瓣段（**不接假人身体**）；瞬身接 blink out/in 的线光段；残影仍用现有实现（不替换） |
| 验收 | `SkillCheck`、`ShadowStepCheck`、`DashTravelProbe`、`DodgeDeliveryProbe`、`--core` + `SkillVfxPreview` 目检 |

### Lane K｜可选（低优先，最后做）

| 项 | 内容 |
|---|---|
| 效果 | `ui/combo-counter`、`ui/crit-number`、`ui/achievement`（**含烘焙英文字体，需改造或不接**）、`weather/*`（全屏 240~360 帧，需自定义裁帧）、`transitions/*`（场景过场，如噩梦切换） |
| 说明 | 只在 Lane A~J 全部落地且 Android 帧率有余量时开；`ui/*` 若接必须裁掉文字层（pixelfx 不支持屏蔽文字，只能裁区域/重绘） |

---

## 5. 明确不接（附原因，避免后续 Agent 重复评估）

| 类别 | 原因 |
|---|---|
| `moves/*`（12 个） | 整段「角色动作 + 靶子受击」演出，含假人，与自动战斗无接口 |
| `status/*`（13 个） | 全部 onBody（画在假人身上），本项目敌人自有精灵；异常状态继续用 `FxParticlePool.*_AURA` |
| `spawn/disintegrate`、`dissolve-burn`、`shatter-death`、`soul-rise`、`respawn-beam` | 同上（onBody），且项目已有 `dissolve.gdshader` 死亡消散 |
| `critters/*`（12 个） | 美术风格可用但与战斗无关；若将来加「宠物/环境生物」再评估 |
| `water/*`、`scifi/*`（除 teleporter-pad） | 题材不符（水/科幻），除非做特定法宝再取 |
| `weather/*` 全屏类 | 320×180 × 240~360 帧，成本高收益低；只取 `fireflies` 等可裁短循环者 |
| `ui/*` 带字类 | 烘焙英文像素字（CRIT/COMBO/LEVEL UP），与中文 UI 体系冲突 |
| 全库 `fonts/Patch Pixel` | **不在 MIT 许可内**，禁止使用 |

---

## 6. 风险与回滚

| 风险 | 处置 |
|---|---|
| 长演出 VRAM 爆炸（flame-pillar 27.8MB） | 导出器强制 `max_frames` + 裁剪；预算闸见第 7 节；超预算的效果不进包 |
| Android glow 表现不符 | 双档 + 真机验收；低档只用烘焙亮部；未验证必须在 CHANGELOG 写明 |
| 假人残留像素 | 目检台 `PixelfxPreview` 每效果格 + 逐车道目检；`--no-actor` 为默认 |
| 锚点偏半个图 | 导出器输出 pivot 校验（非空像素质心 vs pivot 偏差 > 20% 时告警） |
| 与既有粒子特效叠层糊屏 | 每接入点二选一或降配；帧闸 `FRAME_BUDGET_FLIPBOOK`；`PerfProbe` 卡口 |
| 显存/包体超标不可逆 | 单效果独立开关（`FxSheetData` 的 `enabled` 位），一键回退到旧程序化特效（旧实现不删） |

**回滚约定**：每个接入点必须在旧实现处保留一行注释 `# pixelfx 接入点（回退：注释下一行）`，确保单行回退。

---

## 7. 预算与验收口径

- **单效果**：抽稀后帧数 ≤36（loop 类 ≤40）；`frameSize` 裁剪后 ≤ 256×256；raw VRAM ≤ 4MB。
- **总预算**：已接入效果 ≤40 个；FX sheet 合计 raw VRAM ≤ 80MB（Android 真机实测后再放宽/收紧）。
- **性能**：`PerfProbe` 帧耗相对基线回退 ≤0.3ms；`python3 tools/run_test.py --core` 全绿。
- **观感**：每车道出 `tests/PixelfxPreview.tscn` / 对应 `*Preview.tscn` 截图目检；判定几何未动（`BalanceSimCheck` 兜底）。
- **必跑**：`--core` + 车道专项 Check + `PerfProbe`；新增 class_name/素材后先 `$G --headless --path . --editor --quit`。
- **收尾**：每车道追加 `CHANGELOG.md`（记根因/架构点，不记流水账）；`progress.md` 登记表状态改为 ✅。

---

## 8. 三项技术决策（已拍板，执行照此，不要再问）

> 用户口径：「按效果好的来，但不要太影响游戏性能。」以下是本计划的最终口径。

### D-1 发光：**混合档（默认桌面开 HDR，Android 低档自动降级）**

- 桌面（Forward+）：FX sheet 统一挂 `fx_sprite_hdr.gdshader`，按亮度阈值把亮部提到 >1.0 触发项目 glow，取色同源 `GameStyle.FX_HDR_*`。
- Android（`gl_compatibility`）/ 设置里关 glow / `FxBudget.crowded` 档：**不挂材质**，只吃 PNG 烘焙亮部 + `modulate`。
- 代价核算：只是每像素一次 multiply，且只有 FX sheet 节点挂（同屏 ≤ 十几个），相对整屏后处理可忽略；**sheet 特效一律不新增 `PointLight2D`**。
- 真机验收挂起：本机无 Android 设备 → 低档自动生效，`CHANGELOG` 明写「真机未验证，待补测」。

### D-2 打击层：**分频处理（高频走旧粒子，低频/重击走 sheet）**

| 场景 | 方案 |
|---|---|
| 远程高频命中（弹丸齐射、束流 tick） | **保留** `FxParticlePool.HIT_SPARK`（限制流、零贴图，性能最优） |
| 近战/横扫命中、暴击、精英命中、Boss 命中、击杀 | **改用** pixelfx sheet（`impacts/hit-spark` / `crit-hit` / `parry`） |
| 同帧同点 | **只许一层**：先查该点本帧是否已播 sheet，已播则粒子静默（反之亦然）→ 从机制上杜绝糊屏 |

理由：sheet 每帧最多 3 个（`FRAME_BUDGET_FLIPBOOK`），只在「玩家看得清的那几次打击」上花钱；高频弹丸继续用零贴图粒子，帧耗不涨。

### D-3 性能红线（硬闸，写进每个车道验收）

1. **每物理帧** sheet 播放 ≤3（`FxBudget.FRAME_BUDGET_FLIPBOOK`），同点叠层直接丢弃。
2. **同屏并发长演出件（≥24 帧）≤2**，超出降级为只播首 8 帧（一次性判定，不排队）。
3. 单效果 raw VRAM ≤4MB、已接入效果 ≤40 个、FX sheet 合计 ≤60MB（比 §7 的 80MB 收紧）。
4. `PerfProbe` 帧耗相对基线回退 ≤0.3ms；`--core` 全绿。
5. Android 低档额外手段（不改资源）：隔帧播放（30→15fps 视觉档）+ 关闭 HDR 材质 + 跳过小尺寸装饰件。

---

## 9. 游戏内特效替换总表（本计划核心交付物）

列含义：**游戏内件**（代码里的名字）→ **现状实现** → **pixelfx 源** → **处理方式**（替换/叠加/保留）→ **优先级** → **归属车道**。
优先级：P0 = 玩家一眼能看出收益，第一波做；P1 = 第二波；P2 = 有余量再碰。

### 9.1 雷系七路 + 落雷爆发（用户点名：天罚 / 雷电）

| 游戏内件 | 现状实现 | pixelfx 源 | 处理 | 优先级 | 车道 |
|---|---|---|---|---|---|
| **天罚**（暴击单点天雷，贴身光柱） | `ChainLightning.strike_single` + `LightningBolt` 贴身柱 | `lightning/lightning-strike`（240×264 / 90帧 → 抽 30，取「地面符阵充能 → 落雷主柱 → 沿裂缝外发电弧」三段） | **替换**：符阵对齐落点地面、主柱对齐身位、电弧段贴地；锚点 = 落点 | **P0** | E |
| **天劫三雷**（★4 连落三道） | 同上连发 | 同源复用（错相 + 镜像 + scale 递减 0.9/0.8） | 替换（同源多实例，注意 D-3 并发上限） | P1 | E |
| **紫电**（攻击充能链电） | `ChainLightning` 缠身电 + 传导弧（端点实时跟随，已优化） | `lightning/chain-lightning` 的「缠身电团 + 落地爆点」段（**裁掉假人段**） | **叠加**：传导弧保留（它解决了「一屏没归属的乱线」，不要退回），只在首跳/末跳叠 sheet 电团 | P1 | E |
| **雷劫**（击杀链电，尸体起跳） | `ChainLightning` + 尸位起跳 | `lightning/zap-hit`（144×112 / 28帧） | 叠加：尸体位置爆一小团电结 | P1 | E |
| **雷霆弹幕**（弹丸命中引雷） | `ChainLightning` | `lightning/zap-hit`，scale 0.5 | 叠加 | P2 | E |
| **反震电场**（受击向周身放电，水系灵蓝） | `OnHitEffects` 环形放电（半径 == 判定） | `lightning/thunderclap`（288×156 / 58帧 → 抽 30） | **替换环视觉**，半径严格 = `BalanceChain.THORNS_RADIUS`（画多大 == 判多大） | P1 | E |
| **盾碎 / 血海**（盾破血红放电） | `OnHitEffects` 血红放电 + `player_blood_shield` | `shadow/dark-explosion`（血红 palette）或 `explosions/plasma-explosion` | 替换（血红 palette，半径同源；**顺带补「有盾」的可见性**） | P1 | E |
| **兽群**（灵兽群放电） | `ChainLightning` 兽群路 | `lightning/ball-lightning`（loop → 裁 ≤40 帧） | 叠加到灵兽本体（电球萦绕） | P2 | E |
| **落雷爆发七形态**：`thunder` 落雷 | `ThunderBurst` 贴身雷光柱 | `lightning/lightning-strike`（地面段） | 替换 | P0 | E/F |
| 　`fire_rain` 火雨 | `BurstKindFx._draw_fire_rain` | `fire/fire-ring`（改火 palette）或 `explosions/firework-burst` 裁用 | 替换 | P1 | F |
| 　`frost` 冰刺 | `BurstKindFx._draw_frost` | `ice/ice-spikes`（264×112 / 90帧 → 抽 36） | 替换 | P0 | F |
| 　`sonic` 音波环 | `BurstKindFx._draw_sonic` | `explosions/cartoon-pow` 去星形文字不可行 → 用 `lightning/thunderclap` 环段改冷色 | 叠加环 | P2 | F |
| 　`drum` 鼓震波 | `BurstKindFx._draw_drum` | `nature/quake`（288×104 / 93帧 → 抽 30） | 替换 | P1 | F |
| 　`earth` 地裂 | `BurstKindFx._draw_earth` | `nature/earth-spike` / `nature/quake` 地裂段 | 替换 | P0 | F |
| 　`seal` 坠印扬尘 | `BurstKindFx._draw_seal_dust` | `nature/earth-spike`（石柱）或 `holy/smite`（坠印） | 替换 | P1 | F |

### 9.2 武器七行为（全武器通用件）

| 游戏内件 | 现状实现 | pixelfx 源 | 处理 | 优先级 | 车道 |
|---|---|---|---|---|---|
| 近战月牙（长剑/烈焰刀/寒霜剑/青藤剑/血饮狂刀/崩山剑/桃木剑…） | `WeaponArcRenderer` 三层矢量（内锐外羽已优化） | `melee/sword-slash`（136×104）、`heavy-cleave`、`spin-slash`、`thrust`、`uppercut` | **叠加**：矢量弧留作判定同源底，sheet 弧贴在其上（**外缘不得超判定弧**） | **P0** | B |
| 横扫扇面（藤鞭/风扇/聚宝金尺/崩浪锤/金蛟剪…） | `WeaponArcRenderer` SWEEP | `melee/spear-sweep`、`melee/double-slash` | 叠加 | P1 | B |
| 弹丸（飞剑/飞刀/暴雨针/手里剑/毒符/金针符/透骨钉…） | `ProceduralProjectileRenderer` + `ProjectileTrail` | `projectiles/plasma-shot`、`laser-bolt`、`energy-disc`、`magic-missile` | 换皮：sheet 头做「loop 滚动头」，拖尾保留现有（**不加灯**） | P1 | D |
| 光束（紫虹镜类 BEAM） | `BeamRenderer`（HDR 芯 + 光晕已优化） | `arcane/arcane-beam`（264×100 / 36帧 loop） | 叠加：束体 sheet 平铺到实际束长（**不要等比放大变粗**） | **P0** | C |
| 火锥 / 冰锥（火葫芦、冰系 CONE） | `FlameConeRenderer` 三层矢量判定 | `fire/fire-breath`（45帧 loop）、`ice/frost-breath`（36帧 loop） | 叠加：锥内 sheet + 现有粒子，锥口对齐武器口 | **P0** | C |
| 环绕灵宝 13 种（护蝶/冰莲/古钟/昊金轮/离火鸦/玄武佩…） | `ProceduralDroneRenderer` 13 套矢量 | `arcane/arcane-orb`、`ice/ice-crystal`、`holy/sunburst`、`fire/spirit-flame`、`shadow/void-orb`、`pickups/power-star` | 换皮：**只换 ≤6 种核心**（全换会让「灵宝身份」混乱），轨道/判定不动 | P1 | I |
| 炮台（机关弩/剑阵盘/喷火兽） | `TurretUnit` + `ProceduralTurretRenderer` | `projectiles/muzzle-pistol` / `muzzle-smg`（炮口闪光段） | 叠加开火帧 | P2 | C |
| 剑气凌霄 / 万剑归宗（超级悟道） | `SwordQiWave` / `SwordPhantom` | `melee/sword-slash`（小尺寸叠加弧芯）、`melee/scythe-reap`（暗色大月牙给剑气波） | 叠加（**判定的 ±70° 扇区不动**） | P1 | B |

### 9.3 场景 / 交互物 / 掉落

| 游戏内件 | 现状实现 | pixelfx 源 | 处理 | 优先级 | 车道 |
|---|---|---|---|---|---|
| 界碑（充能 / 激活） | `BlessingObelisk` 自绘 | 充能 loop：`arcane/rune-circle`（136×100 / 120帧 → 抽 40）；激活瞬发：`arcane/magic-circle-cast`（118帧 → 抽 40） | 替换/叠加（充能环贴地） | **P0** | I |
| 宝匣开启（藏宝匣 / 聚宝盆） | `ChestBurstFx` 自绘破匣 | `pickups/chest-open`（176×112 / 138帧 → 抽 36） | 替换演出（**掉落表与判定不动**） | **P0** | G |
| 掉落灵珠 / 灵石 / 法宝 | `AstralGem` + `procedural_loot` | 静止 loop：`pickups/gem-spin`、`xp-orb`；拾取瞬发：`collect-burst`；稀有掉落：`loot-beam` | 替换（灵珠是全场最高频物件 → 注意 D-3 上限，只给稀有件上 sheet） | **P0** | G |
| 地面毒潭 / 毒雾 | `PoisonPool` 自绘 | `nature/toxic-puddle`（loop）、`nature/poison-cloud`（loop） | 替换，半径严格 = 判定半径 | P1 | H |
| 生成预警（精英/Boss 落点） | `SpawnIndicator` 自绘 | `spawn/spawn-portal` 的地面符段（115帧 → 抽 36） | 替换地面段 | P1 | H |
| Boss / 精英登场 | `BossTelegraph` + 自绘 | `spawn/summon-rise`（**只取法阵 + 地裂，裁掉怪本体**） | 叠加 | P1 | H |
| 精英法宝掉落光柱 | 现有光柱 | `pickups/loot-beam`（96×176 loop） | 替换 | P1 | G |
| 破境波（第 20 波） | 现有破境演出 | `holy/holy-pillar`（192×232 / 105帧 → 抽 36）+ `holy/sunburst` | 叠加光柱（**破境是全局重演出，允许一次长件**） | P1 | I |
| 场景氛围（场地 / 场外） | `ArenaVisualLayer` / `BeyondBoundaryLayer` | `weather/fireflies`（裁 ≤60 帧 loop）；装饰用 `fire/torch`、`fire/brazier` | 叠加，默认低强度；**不做全屏天气** | P2 | I |
| 聚灵阵 | 现有实现 | `arcane/rune-circle` + `scifi/teleporter-pad` | 叠加 | P2 | I |

### 9.4 角色技能与状态

| 游戏内件 | 现状实现 | pixelfx 源 | 处理 | 优先级 | 车道 |
|---|---|---|---|---|---|
| 治疗 / 回春术 | `PlayerSkillVfx` 青莲甘露阵 | `holy/heal`（**`--no-actor`，只取灵光花瓣与光斑段**）、`nature/healing-bloom` | 叠加 | **P0** | J |
| 闪避 / 缩地成寸（残影） | `PlayerSkillVfx` dash（纯白锋芒+裂痕+残影） | `shadow/blink-out` + `arcane/blink-in` 的线光段 | 叠加在起手/落地两端（**残影实现保留**） | P1 | J |
| 影爆 | 自绘影层爆炸 | `shadow/dark-explosion`（抽小尺寸） | 替换 | P1 | J |
| 药爆 | 自绘药雾 | `nature/spore-burst`、`nature/acid-splash` | 替换 | P1 | J |
| 无敌 / 金光护体 | `PlayerSkillVfx` aegis 椭球罩 | `holy/divine-shield`（`--no-actor` 罩面段） | 叠加罩面流光（**不填满罩体**，避免「死皮感」） | P2 | J |
| 疾行 / 急速（风轮飘带） | `PlayerSkillVfx` 风轮 | — | **保留**（现有风轮辨识度高、成本低） | — | — |
| 异常状态（燃烧/中毒/冰缓/雷伤） | `FxParticlePool.*_AURA` | `status/*` 全类 | **不接**（画在假人身上，见 §5） | — | — |

### 9.5 敌人 / Boss / 死亡

| 游戏内件 | 现状实现 | pixelfx 源 | 处理 | 优先级 | 车道 |
|---|---|---|---|---|---|
| 小怪死亡消散 | `dissolve.gdshader` + 墨屑粒子 | — | **保留**（项目特色件，不换） | — | — |
| 精英 / Boss 死亡爆裂 | `FxParticlePool.DEATH_BURST` + 冲击环 | `explosions/plasma-explosion`（52帧 → 30）、`shadow/dark-explosion` | 叠加（DEATH_BURST 帧闸不变） | **P0** | H |
| 敌人受击闪白 / 接触伤 | `hit_flash` shader + `JuiceEffect` | — | 保留 | — | — |
| 精英光环 / 变异体型 | 自绘 | `holy/halo`（actor，`--no-actor` 环段） | 叠加（可选） | P2 | H |
| 灵兽 / 灵宠 | `SpiritBeast` / `SpiritPet` 自绘 | `critters/wisp`、`critters/ghost`（灵体题材最贴） | 换皮（可选，需与现有身份色协调） | P2 | I |

### 9.6 明确「保留不动」清单（防止白白返工）

`dissolve.gdshader` 死亡消散、境界光环 `PlayerAura`、★4 太虚霓虹气场 `StarAuraFx`、结算屏 `ResultFx`、步伐轻尘、拾取 `PICKUP_POP`、异常体表粒子（BURN/POISON/CHILL_AURA）、**链电传导弧（端点实时跟随的优化成果）**、火锥/毒潭/AoE 的判定几何、`AoeTelegraph` 预警圈、`JuiceEffect` 冲击环（除 9.5 精英死亡一栏叠加）。

---

## 10. 整体质感提升的五条主线（怎么「一起变好」而不是「东一块西一块」）

1. **统一发光语言**：所有特效的「亮部」只走一条通道（`GameStyle.FX_HDR_*` + HDR 提亮 shader），**禁止各地自己描白边**。这是观感从「各种白线乱飞」变成「一套世界观」的最短路径。
2. **打击帧 + 顿帧配合**：pixelfx 的 `impacts/*` 自带 2 帧白闪（impact frame），正好补上项目现在缺的「重击顿帧视觉」。命中 sheet 的起始帧要与 hitstop 同拍触发（同帧 → 观感最脆）。
3. **元素辨识靠调色不靠重画**：同一份源效果换 palette 出五行五套（`--opts '{"palette":...}'`），保证「火=炽阳橙 / 雷=金白紫 / 冰=寒蓝 / 土=玄黄 / 木=青碧」全场一致，且零新增美术成本。
4. **层次补全（现在缺的环境反馈）**：地面焦痕 / 水波 / 风尘等 decal 类用 pixelfx 的静态段补（`impacts/*` 尾段、`nature/*` 地面段），贴在 `GroundDecal` 层；**画多大 == 判多大**，只做装饰不暗示范围。
5. **一屏只留一个主角演出**：长演出件（`spawn-portal` / `earth-spike` / `flame-pillar` / `magic-circle-cast`）只给 Boss、精英、破境波、界碑、开匣这五类「事件时刻」；小怪与小武器一律用 ≤16 帧的轻量件 → 画面有起伏，性能有上限。

### 收尾检查表（每车道照抄）

- [ ] 用 `--no-actor` 导出，目检无假人残留
- [ ] 锚点偏移正确（`offset = pivot - frameSize/2`），特效不偏半个图
- [ ] sheet 未超出判定几何（火锥/毒潭/AoE/反震环半径一致）
- [ ] 同帧同点无叠层（D-2 分频处理生效）
- [ ] `FRAME_BUDGET_FLIPBOOK` / 并发上限 / VRAM 预算未破（D-3）
- [ ] `--core` + 车道专项 Check + `PerfProbe` 全绿
- [ ] 出图目检（`tests/PixelfxPreview.tscn` 或对应 `*Preview.tscn`）
- [ ] 旧实现保留一行回退注释；`CHANGELOG.md` 已追加；`progress.md` 登记 ✅
