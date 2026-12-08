# 剑士（Q-xiuxian）全量视觉特效优化计划

> 本计划供分派给执行 Agent 按步骤实施。每个任务（T-x.y）尽量自包含：目标、涉及文件、做法、验收标准齐全。
> 项目根目录：`/Users/a1/Documents/01Code/Godot/t-1`，Godot 4.7 Forward+，Android APK + 桌面调试。
> **执行前必读项目根目录 `AGENTS.md`**，本计划不复述其中规范，只做特效侧补充。

---

## 0. 风格北极星与总原则

### 0.1 风格定位

> **「空洞骑士的冷冽氛围打底，死亡细胞的颗粒手感打点」**

- **环境层**（地图/氛围/过场）→ 偏空洞骑士：冷、静、留白、细辉光、克制的 bloom。
- **战斗层**（命中/击杀/拾取）→ 偏死亡细胞：脆、碎、快、颗粒爆发，单次特效寿命 ≤0.4s。
- **稀有事件**（升级/悟道/界碑/Boss）→ 两作融合：空洞式螺旋汇聚 + 死亡细胞式爆发收尾（两段式）。
- 修仙调性约束：碎片抽象为「灵光碎屑/符纸残片/墨色魂屑」，不做血肉感。

### 0.2 五条铁律（任何任务不得违反）

1. **视觉升级，判定不动** — 「画多大==判多大」同源铁律保留（火锥/毒潭/AoE 圈）。粒子、辉光只作装饰层，不糊过判定边界。
2. **HDR 超白起辉通道优先** — 项目已开 `viewport/hdr_2d=true`，`Main.tscn` 的 WorldEnvironment `glow_hdr_threshold=1.0`：`Color` 分量 >1.0 自动起辉，零额外开销。能用它就不用新机制。
3. **灯数封顶** — PointLight2D 是 Forward+ 2D 最大成本项。现有 `AstralGem.GEM_LIGHT_CAP=8`、`BladeProjectile LIGHT_CAP=6` 等约定必须沿用；新灯先进 T-0.3 的预算表。全场动态灯总数 ≤20。
4. **粒子必须池化 + 帧预算闸** — 禁止现建现删。复用 `JuiceEffect` 的池化/限流模式（`POOL_CAP=128`、`IMPACT_POP_FRAME_BUDGET=6`、`DEATH_BURST_FRAME_BUDGET=3`）。
5. **每批必跑测试** — `python3 tools/run_test.py --core`（核心基线 ~18s，自带看门狗）+ 任务卡上列出的专项 Check。新增 `class_name` 或新素材后先跑 `$G --headless --path . --editor --quit`（`G=/Applications/Godot.app/Contents/MacOS/Godot`）。

### 0.3 历史教训（硬约束，写进验收）

`scripts/systems/JuiceEffect.gd` 文件头记录：受击火花、死亡爆散曾因「与命中点脱锚、在空白处乱闪」被用户拍板整体下线。
**本轮重新引入命中/死亡粒子时，验收必须包含：**

- 粒子发射点 == 实际命中点/尸体位置（弹丸命中坐标、敌人 global_position），严禁用武器位置或玩家位置近似。
- 同帧限流闸生效（沿用既有 FRAME_BUDGET 常量，宁缺勿糊）。
- `tests/HitFxVisibilityCheck.tscn` 通过。

### 0.4 执行通用收尾（每个任务都要做）

- 追加 `CHANGELOG.md`（格式 `## YYYY-MM-DD #序号`，新的在上，只记根因/架构变动）。
- 改了 UI 文案才需要 `subset_fonts.py`；纯特效不涉及。
- 真机/编辑器目视验收：特效类改动 headless 测试只能验逻辑，**每批结束后必须开编辑器或 `tests/*Preview.tscn`（不加 --headless）目检一次**。

---

## 1. 阶段总览与依赖

| 阶段 | 内容 | 依赖 | 建议排期 |
|---|---|---|---|
| P0 基础设施 | HDR 色表 / 粒子池 / 灯预算表 / glow 调参 | 无 | 第 1 天 |
| P1 打击反馈 | 命中火花 / 死亡消散 / 拾取吸附 / 暴击加档 | P0 | 第 1-2 天 |
| P2 武器特效通刷 | 8 类武器渲染器逐个升级 | P0（P1 更佳） | 第 2-4 天 |
| P3 角色与敌人演出 | dissolve / 技能 / 升级仪式 / 残影 / 生成预警 | P0 | 第 3-5 天 |
| P4 场景氛围 | 结界流光 / 飘雾视差 / 环境光尘 / Boss 波变奏 | P0 | 第 5-6 天 |
| P5 UI 与结算反馈 | 稀有度辉光 / 结算屏 / 跳字强化 | P0 | 第 6 天 |
| P6 可选高档位 | 热浪扭曲 / 屏幕冲击波（默认关） | P0-P2 | 最后 |

**并行避让**：`Player.gd` / `EnemyBase.gd` / `FloatingWeapon.gd` / `GameStyle.gd` 是共享串行热区，同一时刻只许一个任务改；`scripts/weapons/` 下各 Renderer 相互独立。**完整并行编排见第 11 节（三车道波次图），本节排期仅表依赖先后。**

---

## 2. P0 基础设施（4 个任务，串行）

### T-0.1 建立 FX_HDR 发光色表

- **目标**：全项目发光色统一定义，消灭散落的超白魔法数字（现有 `LightningBolt.gd` 里 `Color(2.4,2.3,1.9)` 这类）。
- **文件**：`scripts/ui/GameStyle.gd`（唯一取色入口，串行文件，改前 `git status` 确认无人占用）。
- **做法**：新增 `FX_HDR` 段常量，按五行 + 通用档位定义双份色（普通色 / HDR 发光色），例如 `FX_HDR_FIRE := Color(2.2, 1.1, 0.5)`、白芯档 `FX_HDR_CORE := Color(2.6, 2.5, 2.3)`。注释写明「分量 >1.0 触发 glow，阈值见 Main.tscn Environment」。
- **验收**：`run_test.py --core` 过；`LayoutCheck` 过（动了 GameStyle 必跑）。

### T-0.2 新建 FxParticlePool 粒子池

- **目标**：全游戏一次性爆发粒子的唯一入口。
- **新文件**：`scripts/systems/FxParticlePool.gd`（`class_name FxParticlePool`，挂为 Main 子节点，**不做 autoload**，避免全局状态测试钉不住）。
- **做法**：
  - 预实例化 24 个 `GPUParticles2D`（`one_shot=true`，`explosiveness≈0.9`），按 key 取用、播放完归还。
  - 粒子贴图：运行时 `Image` 程序生成 2 张 32×32 贴图——① 径向软光斑（命中/光珠用）；② 小方块碎屑（死亡细胞式颗粒感用）。节点 `texture_filter = Linear`（全局是 Nearest，FX 需单独覆盖）。
  - API 形如 `burst(kind: int, pos: Vector2, element: int, scale := 1.0)`，kind 枚举：`HIT_SPARK / DEATH_WISP / DEATH_BURST / EMBER / SOUL_ORB / LEVEL_PILLAR`。
  - 随机性只用 `GameManager.rng`（玩法铁律 3）。
  - 发射器上限：同屏活跃 ≤30；单发 6-16 粒；命中类寿命 ≤0.35s。
- **验收**：`run_test.py --core` 过 + `tests/perf_probe.tscn`（若有对应 run_test 名则用 `python3 tools/run_test.py perf_probe`）帧耗不回退；新增 class_name 后先跑编辑器扫描。

### T-0.3 灯预算表

- **目标**：把分散的 LIGHT_CAP 汇总成单一可查预算。
- **文件**：在 `scripts/systems/FxParticlePool.gd` 同目录新建 `FxBudget.gd`（纯常量 + 注释，或作为 GameBalance 注释段——任选，保持简单）。
- **内容**：列出 AstralGem 8 / BladeProjectile 6 / ThunderBurst / SunOrb / 界碑 等现有名额与全场 ≤20 上限，后续任务加灯先在此登记扣名额。
- **验收**：`run_test.py --core` 过。

### T-0.4 Glow 与暗角调参

- **文件**：`scenes/main/Main.tscn`（`WorldEnvironment` 的 Environment sub_resource）+ `vignette_soft.gdshader` 调用参数。
- **做法**：`glow_intensity 0.3 → 0.4~0.45` 试档，`glow_bloom 0.0 → 0.03~0.05`；常态暗角稍微加深（幅度 ≤15%）。**每次只动一个参数**，编辑器目检对比，不过曝不糊字为准。
- **验收**：目检通过（无 headless 判据）；`run_test.py --core` 过。
- **回滚预案**：tscn 单行参数，git diff 可逆。

---

## 3. P1 打击反馈（5 个任务）

> 全部遵守 0.3 的锚定与限流约束。涉及 `EnemyBase.gd` 的任务串行。

### T-1.1 命中火花（死亡细胞式碎屑）

- **文件**：`scripts/weapons/BladeProjectile.gd`（命中回调处）、`FxParticlePool.gd`。
- **做法**：弹丸命中点调 `FxParticlePool.burst(HIT_SPARK, hit_pos, element)`：6-10 粒小方块碎屑，初速高（200-400px/s）、重力轻微、0.2-0.3s 衰减；按五行取 `FX_HDR_*` 色，其中 1-2 粒 HDR 色起细辉。受 `IMPACT_POP_FRAME_BUDGET` 同款限流（可在 FxParticlePool 内建 `_hit_frame_budget`）。
- **验收**：`HitFxVisibilityCheck` 过；`weapon_per_hit_check`、`BeamConeCheck` 过；perf_probe 不回退；目检：火花贴着命中点炸，不在空白处闪。

### T-1.2 小怪死亡：墨色魂屑上飘（空洞骑士式）

- **文件**：`scripts/entities/EnemyBase.gd` 死亡流程（尸体塌缩处）。
- **做法**：塌缩同时发 `DEATH_WISP`：4-6 粒暗色（墨黑/靛青带微紫）粒子向上缓飘 0.5s、水平微摆，安静消散。**不加灯、不加 HDR**（小怪要安静，把辉光预算让给精英）。
- **验收**：`KillKnockbackCheck`、`EarlyClearCheck` 过；目检 20 怪同屏死亡不糊、帧率稳。

### T-1.3 精英/Boss 死亡：爆裂 + 光珠磁吸（死亡细胞式）

- **文件**：`EnemyBase.gd`（精英分支）、`scripts/entities/BossEnemy.gd`、`scripts/entities/AstralGem.gd`。
- **做法**：两段式——① `DEATH_BURST`：10-14 粒 HDR 灵光碎屑径向爆开 + 短冲击环（复用 `JuiceEffect.SHOCKWAVE`）；② 已有掉落灵珠改「先小幅抛物弹出、0.2s 后磁吸加速折向玩家」，磁吸段带短拖尾（复用 `ProjectileTrail` 思路的 1 条 Line2D 或直接用粒子拖尾）。受 `DEATH_BURST_FRAME_BUDGET=3` 闸。
- **验收**：`KillKnockbackCheck`、宝箱/掉落相关 Check（`ChestEconomyCheck` 等）过；目检磁吸轨迹自然、不穿 UI。

### T-1.4 暴击反馈加档

- **文件**：`BladeProjectile.gd` / 伤害结算处（`GameBalance`/`BalanceCombat` 只读数值，不改逻辑）、`scripts/systems/DamageNumber.gd`。
- **做法**：暴击时命中火花粒子数 ×2、尺寸 ×1.5、全体 HDR 色；暴击跳字描边色接 `FX_HDR` 绯金。hit-stop 与绯金闪白已有，不动。
- **验收**：`DamageComboCheck` 过；目检暴击与普通命中一眼可辨。

### T-1.5 拾取反馈强化

- **文件**：`scripts/systems/JuiceEffect.gd`（`PICKUP_POP`）、掉落物渲染 `scripts/entities/procedural_loot/ProceduralLootRenderer.gd`。
- **做法**：拾取瞬间在 PICKUP_POP 基础上叠 3-5 粒光点，0.15s 内吸附飞向玩家后湮灭；灵玉/灵石静止态加 4s 周期微光呼吸（渲染器已有 20Hz 节流，在其上改 alpha 曲线，零新增节点）。
- **验收**：`run_test.py --core`；目检大量掉落物场景呼吸不同相（按 instance_id 错相，照抄 JuiceEffect 既有做法）。

---

## 4. P2 武器特效通刷（8 个任务，同目录任务可并行）

> 通用原则：判定层几何不动；每个渲染器先看文件头注释再动手；改完跑对应专项 + core。

### T-2.1 近战月牙：内锐外羽 + 短拖尾（空洞骨钉 × 死亡细胞弧光）

- **文件**：`scripts/weapons/WeaponArcRenderer.gd`。
- **做法**：现有三层（外低透/中亮/内白芯）调整透明度曲线——**内缘锐利、外缘羽化拉长**（外缘 alpha 从现值渐变到 0 的区段加宽）；白芯接 `FX_HDR_CORE`。挥砍瞬间挂 1 条 0.1-0.15s 渐隐的双层 Line2D 短拖尾（复用 `ProjectileTrail.gd` 结构，别新造轮子）。
- **验收**：`weapon_aim_check` / `weapon_aim_preview`（preview 目检）过；`run_test.py --core`。

### T-2.2 紫虹镜光束：HDR 芯 + 光晕 + 命中灯

- **文件**：`scripts/weapons/BeamRenderer.gd`。
- **做法**：① 内芯接 `FX_HDR` 紫色档超白；② 光束两端加径向光晕圆（低透明叠加的渐变多边形或软光斑贴图 Sprite2D，随光束缩放）；③ 命中端挂短寿命 PointLight2D（在 FxBudget 登记 1-2 名额）+ 命中点粒子溅射（T-1.1 的 HIT_SPARK 紫色变体）。
- **验收**：`BeamConeCheck` 过；灯预算表更新；目检光束不再像"线段"。

### T-2.3 火葫芦火锥：粒子火焰流 ★用户点名

- **文件**：`scripts/weapons/FlameConeRenderer.gd` + `FxParticlePool`。
- **做法**：**三层矢量判定层原样保留**；其上叠装饰粒子层——锥口持续喷 `EMBER`（锥形扩散、初速顺锥向、上飘、0.4-0.6s 渐隐缩短），锥缘随机位置冒火舌粒子。发射器复用池，发射方向由宿主每 20Hz 更新一次（照抄 `VisualRate` 节流约定）。颜色：根 `FX_HDR_FIRE` → 梢暗红渐变。
- **验收**：`BeamConeCheck` 过（判定未动）；perf_probe 帧耗记录进 CHANGELOG；目检"火是活的"且外缘不超过判定锥。

### T-2.4 弹丸：HDR 头部辉光 + 拖尾提亮

- **文件**：`scripts/weapons/ProceduralProjectileRenderer.gd`、`ProjectileTrail.gd`。
- **做法**：彗尾多边形头部色接 FX_HDR（过阈值起辉，弹丸自带光感）；`ProjectileTrail` 双层 Line2D 尾部顶点色同步提到 HDR 低档。
- **验收**：`BulletPreview.tscn`（无 headless 目检）、`weapon_per_hit_check`、`run_test.py --core`。
- **注意**：`BladeProjectile` 常驻 6 灯已够，**不给弹丸加新灯**。

### T-2.5 闪电/落雷：电弧余韵

- **文件**：`scripts/weapons/LightningBolt.gd`、`ThunderBurst.gd`。
- **做法**：闪电芯已是 HDR 超白，做的是**余韵**：雷命中后 0.2s 内从命中点散 3-5 条微型电弧（短 Line2D 随机折线，复用锯齿生成函数）+ 少量火花粒子；ThunderBurst 雷柱消散时顶端电弧四散。落雷命中瞬间屏幕微亮脉冲（复用 `GameManager.pulse_damage_vignette` 同款通道反向打亮，参数新加一个）。
- **验收**：`thunder_check` 过；`run_test.py --core`。

### T-2.6 落点分化 BurstKindFx 九形态强化

- **文件**：`scripts/weapons/BurstKindFx.gd`。
- **做法**：九形态（火雨/冰刺/音波/鼓震/地裂/坠印等）逐个过一遍：命中帧各加 2-4 粒对应材质粒子（火→EMBER、冰→白蓝碎屑、地裂→褐尘）；核心色统一接 FX_HDR 对应档位。几何（判定半径派生）不动。
- **验收**：`run_test.py --core` + 相关武器专项；目检九形态逐个截图对比。

### T-2.7 环绕灵宝：核心起辉

- **文件**：`scripts/weapons/ProceduralDroneRenderer.gd`、`SunOrb.gd`。
- **做法**：灵蝶/玉莲/古钟/金轮/火鸦等 13 种环绕体核心色接 FX_HDR 低档（1.2-1.5 倍即可，环绕体多，过亮会糊成一团）；SunOrb 已有灯不动。
- **验收**：`run_test.py --core`；目检 6 个以上环绕体同屏辨识度。

### T-2.8 炮台：开火闪光

- **文件**：`scripts/weapons/TurretUnit.gd`。
- **做法**：开火帧炮口 1 帧 HDR 闪光多边形 + 2-3 粒碎屑；弹道弹丸吃 T-2.4 的通刷红利。
- **验收**：`turret_check` 过。
- **注意**：`TurretUnit.gd` 严禁硬引用 `EnemyBase`（AGENTS.md 坑 12），保持 `has_method` 鸭类型。

---

## 5. P3 角色与敌人演出（6 个任务）

### T-3.1 死亡消散 dissolve shader ★收益最高单件

- **新文件**：`assets/shaders/dissolve.gdshader`；挂在 `EnemyBase.gd` 尸体材质（与 `hit_flash_mat` 的关系先读代码——如已用 ShaderMaterial 则需合并参数或分节点）。
- **做法**：噪声阈值消融 + 消融边缘 HDR 描边色（灵体溃散感）。噪声贴图运行时程序生成 64×64 平铺噪声（一张全项目共用）。参数：`dissolve: 0→1`、`edge_color`、`edge_width`。普通怪 dissolve 0.4s，精英 0.8s，Boss 1.2s + 同步 T-1.3 爆裂。
- **验收**：`AtlasSkipCheck`（闪白材质判据，**改材质结构必跑**）、`KillKnockbackCheck` 过；目检三档敌人各看一遍。

### T-3.2 玩家技能特效强化

- **文件**：`scripts/entities/PlayerSkillVfx.gd`。
- **做法**：金光护体/疾风轮/神行破空/缩地瞬身/回春甘露五技能逐个：描边接 FX_HDR；释放瞬间 4-8 粒对应色粒子；回春甘露改「灵光从四周螺旋汇聚到角色」（粒子脚本贝塞尔轨迹，空洞骑士 Focus 感）。
- **验收**：`run_test.py --core`；技能专项（若有 `tests/` 下技能 Check 则跑）。

### T-3.3 升级仪式感：两段式光柱

- **文件**：升级触发处（`Player.gd` / `WaveSpawner._enter_wave_break` 链路）、`FxParticlePool.LEVEL_PILLAR`。
- **做法**：① 汇聚段 0.4s：金色灵气粒子从四周螺旋吸入角色；② 爆发段：脚下金色光柱（HDR 渐变梯形，0.3s 拔起后收）+ 冲击环。
- **验收**：`HudLevelFxCheck` / `HudLevelFxProbe` 过；目检节奏：汇聚→爆发两段可辨。

### T-3.4 冲刺/瞬身残影

- **文件**：神行破空/缩地瞬身触发处（`Player.gd` 或 `PlayerSkillVfx.gd`）。
- **做法**：位移路径上留 2-3 帧角色剪影（复制当前 Sprite 帧的 Sprite2D，modulate 冷蓝半透明，0.15s 渐隐回收进池）。**1-2 帧就够，不做长拖尾**。
- **验收**：`DashTravelProbe`、`DodgeDeliveryProbe` 过；目检残影不挡伤害跳字。

### T-3.5 境界光环

- **文件**：`Player.gd`（或新子节点脚本 `scripts/entities/player_aura.gd`，**优先新文件**，Player.gd 是热区）。
- **做法**：脚下按当前境界/悟道层数显示 1-3 圈细环：HDR 细环 + 缓慢旋转 + 4s 呼吸明灭；纯视觉零判定；节点画在角色阴影层附近，Y 排序照抄现有约定。
- **验收**：`EntitySizeProbe` 过（不撑大判定框）；目检。

### T-3.6 生成预警与界碑充能强化

- **文件**：`scripts/entities/SpawnIndicator.gd`、`BlessingObelisk.gd`。
- **做法**：SpawnIndicator 妖气符印凝聚时加内向收拢粒子（敌人"从灵气里凝出来"）；界碑充能 CPUParticles 改外圈螺旋吸入（空洞 Focus 式），`desaturate` 灌灵 shader 不动。
- **验收**：`obelisk_charge_readout_check` 过；目检。

---

## 6. P4 场景氛围（5 个任务）

### T-4.1 结界光幕流光 shader

- **新文件**：`assets/shaders/boundary_flow.gdshader`；改 `scripts/main/ArenaVisualLayer.gd`。
- **做法**：结界圈从 10Hz 重绘改 UV 流动 shader（流光沿法阵缓慢转动），省电且"活"。**只改结界圈，太极四象/灵脉刻槽/镇魂阵角保持 _draw 不动**（一次只动一块）。
- **验收**：`run_test.py --core`；目检 30 秒流光连续无跳变。

### T-4.2 结界外深渊：飘雾视差 + 远景光柱

- **文件**：`scripts/main/BeyondBoundaryLayer.gd`。
- **做法**：现有 `PARALLAX_FACTOR=0.45` 剪影层之上加 2 层慢速飘雾（大尺寸半透明噪声贴图，视差系数 0.3 / 0.6 反向缓飘，modulate alpha ≤0.15）；远景加 3-5 条竖直光柱剪影（半透明梯形渐变，死亡细胞背景式）。
- **验收**：目检镜头移动时三层速度可辨；无 headless 判据，跑 core 即可。

### T-4.3 环境光尘分层 + Boss 波变奏

- **文件**：`scripts/main/Main.gd`（dust/petal CPUParticles 构建处）、`WaveSpawner.gd`（Boss 波信号）。
- **做法**：① 尘埃粒子改「灵气光尘」：更大、更慢、更低透明、按深度分 2 层（近层大而稀、远层小而密）；② Boss 波/最后 5 波时切换粒子色为暗红「煞气碎屑」并缓沉，波结束切回——环境粒子本身成为战况提示。
- **验收**：`run_test.py --core`；目检两态切换平滑（1s 渐变，别跳变）。

### T-4.4 灵脉刻槽 HDR 脉动

- **文件**：`scripts/main/ArenaVisualLayer.gd`（灵脉刻槽绘制段）。
- **做法**：刻槽色接 FX_HDR 低档 + 6s 周期明灭呼吸（复用 10Hz 重绘通道改色值即可，零新节点）。
- **验收**：`run_test.py --core`；目检呼吸不晃眼（振幅 ≤30% alpha）。

### T-4.5（可选，最后做）CanvasModulate 冷蓝调性

- **做法**：主场景加 CanvasModulate 极浅冷蓝（如 `#e8edf5`）统一调性。
- **风险**：改变全游戏观感基调，需全场景 + 全 UI 目检回归。
- **验收**：`LayoutCheck` + 全 Preview 场景目检；用户确认后才合入。

---

## 7. P5 UI 与结算反馈（4 个任务）

### T-5.1 稀有度辉光配色体系（哈迪斯式）

- **文件**：`scripts/ui/levelup/LevelUpCardFactory.gd`、`scripts/ui/shop/`（金币阁卡工厂）、`GameStyle.gd`。
- **做法**：悟道五档候选 / 道具稀有度按 白/蓝/紫/金 分档，卡框描边与选中光接 FX_HDR 对应档（普通白不发辉、金色档 HDR 起辉）。**只是换色，不动布局**。
- **验收**：`LayoutCheck`、`LevelUpLayoutPreview`（目检）、`BenefitIconTapCheck` 过。
- **注意**：GameStyle/WaveShop/LevelUpDialog 均热区，串行执行。

### T-5.2 结算屏强化

- **文件**：`scripts/ui/ResultFx.gd`。
- **做法**：`victory_rain` 星屑加 HDR 金色粒 + 少量大颗粒慢速飘落层次；`defeat_gloom` 朱砂暗晕加 1-2 缕上升墨色魂屑（呼应 T-1.2）。保持「自绘不走 GPUParticles」的既有决策。
- **验收**：`run_test.py --core`；目检胜负两态。

### T-5.3 伤害跳字强化

- **文件**：`scripts/systems/DamageNumber.gd`。
- **做法**：暴击跳字描边接 FX_HDR 绯金（与 T-1.4 同源）；普通跳字不动。已有关键特性（池化/聚合窗/过冲）全保留。
- **验收**：`DamageComboCheck` 过。

### T-5.4 Boss 登场演出

- **文件**：`BossEnemy.gd`、`WaveSpawner.gd` Boss 波分支。
- **做法**：Boss 落位时：地面符印大阵先亮 0.5s → Boss 凝聚成形（dissolve 反向播放，复用 T-3.1 shader）→ 冲击环 + 短震屏（走 `GameBalance` 镜头创伤段既有通道）。
- **验收**：`BossTelegraphCheck` 过；目检。
- **注意**：震屏只给这一处（AGENTS.md 坑 6：普通命中不加创伤）。

---

## 8. P6 可选高档位（2 个任务，默认关闭）

### T-6.1 热浪扭曲（火锥/火雨区域）

- **做法**：屏幕空间 refraction shader，需 back buffer copy，Android 低端机有掉帧风险。做成 `Settings` 画质开关项，默认关。
- **验收**：perf_probe 两档各测一次，帧耗数据进 CHANGELOG。

### T-6.2 受击屏幕冲击波

- **做法**：Boss 重击命中玩家时从受击点扩散径向扭曲环（复用 vignette 的 ColorRect 通道换 shader 参数）。同样走画质开关。
- **验收**：`ContactDamageCheck` 过；目检。

---

## 9. 性能红线（所有任务共享）

| 项 | 上限 |
|---|---|
| 同屏活跃粒子发射器 | ≤30 |
| 单次爆发粒子数 | ≤16 |
| 全场动态 PointLight2D | ≤20（FxBudget 登记制） |
| back buffer copy 效果 | 全项目 ≤1 处且可关 |
| 重绘节流 | 遵守 20Hz/40Hz `VisualRate.interval()` 约定 |
| 地面特效 Y 排序 | 钉 `GROUND_SORT_Y=-100000`（照抄 GroundDecal/PoisonPool） |
| 特效内随机 | 只用 `GameManager.rng` |

---

## 10. 执行流程

见第 11 节「并行执行流程设计」（3 Agent 车道制）与 11.5「原始线性顺序」（单 Agent 备用）。

**每批完成 Definition of Done**：core 基线全过 + 任务卡专项全过 + 编辑器目检通过 + CHANGELOG 已记 + 用户目视验收。

---

## 11. 并行执行流程设计（推荐，3 Agent 车道制）

### 11.1 冲突分析结论

任务间的硬约束只有两类：

1. **基建依赖**：所有粒子/HDR 任务依赖 T-0.1（色表）+ T-0.2（粒子池）。→ **P0 必须先行且串行**（1 个 Agent，约 1 天），完成后冻结 `FxParticlePool` API——**所有 kind（HIT_SPARK/DEATH_WISP/DEATH_BURST/EMBER/SOUL_ORB/LEVEL_PILLAR）在 T-0.2 一次性定义全**，后续任务只调用、不再改池子，从源头消灭下游冲突。
2. **同文件冲突**：只有同改一个文件才互斥。冲突矩阵如下（●=该任务占用）：

| 文件 | 占用任务 |
|---|---|
| `GameStyle.gd` | T-0.1 → T-5.1（跨阶段，天然错开） |
| `EnemyBase.gd` | T-1.2 / T-1.3 / T-3.1 |
| `BossEnemy.gd` | T-1.3 / T-5.4 |
| `BladeProjectile.gd` | T-1.1 / T-1.4 |
| `DamageNumber.gd` | T-1.4 / T-5.3 |
| `ArenaVisualLayer.gd` | T-4.1 / T-4.4 |
| `WaveSpawner.gd` | T-4.3 / T-5.4 |
| `Player.gd` | T-3.3（T-3.4 改放 PlayerSkillVfx 后不再碰 Player.gd） |
| `PlayerSkillVfx.gd` | T-3.2 / T-3.4 |
| `Main.gd` / `Main.tscn` | T-0.2（挂池）/ T-0.4 / T-4.3 / T-4.5 |

### 11.2 同文件任务合并（4 处，把串行变单任务）

| 合并后 | 包含 | 理由 |
|---|---|---|
| **T-1A 命中反馈** | T-1.1 + T-1.4 + T-5.3 | 都碰 BladeProjectile/DamageNumber，一个 Agent 一次做完 |
| **T-1B 死亡演出** | T-1.2 + T-1.3 | 都碰 EnemyBase，小怪消散+精英爆裂本就是一套 |
| **T-3B 技能与残影** | T-3.2 + T-3.4 | 残影实现落 PlayerSkillVfx.gd，合并后 Player.gd 只剩 T-3.3 独占 |
| **T-4A 法阵活化** | T-4.1 + T-4.4 | 同文件 ArenaVisualLayer，结界流光+灵脉脉动一次改完 |

### 11.3 三车道波次图

```
Wave 0（串行，1 Agent，~1 天）── 唯一全局闸门
  T-0.1 → T-0.2 → T-0.3 → T-0.4
  闸门：编辑器扫描 + core 基线过 + FxParticlePool API 冻结

Wave 1（3 Agent 并行）
  车道 A 战斗反馈：T-1A → T-1B → T-1.5
  车道 B 武器批 1：T-2.1 → T-2.2 → T-2.3 → T-2.4
  车道 C 场景氛围：T-4A → T-4.2 → T-4.3
  （P4 不依赖粒子池，与战斗完全无文件交集，可安全并进）

Wave 2（3 Agent 并行）
  车道 A 敌人演出：T-3.1（EnemyBase 已释放）→ T-5.4（BossEnemy/WaveSpawner 均已释放）
  车道 B 武器批 2：T-2.5 → T-2.6 → T-2.7 → T-2.8
  车道 C UI 与周边：T-5.1（GameStyle 已释放）→ T-5.2 → T-3.6 → T-3.5

Wave 3（2-3 Agent 并行）
  车道 A：T-3.3（Player.gd 独占）
  车道 B：T-3B（PlayerSkillVfx.gd，与 T-3.3 文件不冲突）→ T-4.5（需用户确认）
  车道 C：P6 可选项（T-6.1 / T-6.2，默认关）
```

**总时长**：线性约 6 天 → 并行约 **2.5-3 天**（Wave 0 ×1 + Wave 1-3 各约 0.5-1 天）。
**2 Agent 版**：Wave 1/2 的 B、C 车道合并串行，总时长约 3.5-4 天。

### 11.4 并行协作纪律（每个 Agent 开工前必读）

0. **进度登记唯一入口：项目根目录 `progress.md`** — 本计划是「任务内容」的真话源，`progress.md` 是「进度状态」的真话源。领取/开发中/完成三阶段都必须到 `progress.md` 登记，协议详见该文件。
1. **开工先 `git status --short`**：目标文件有未提交改动先问，不硬改（AGENTS.md 既有约定）。
2. **热区文件一次一个**：`EnemyBase.gd`（Wave1 车道A → Wave2 车道A）、`GameStyle.gd`（Wave0 → Wave2 车道C）等按波次图交接，不抢跑。
3. **`FxParticlePool.gd` Wave 0 后冻结**：后续任务发现缺 kind，提需求回来补，不自行改池。
4. **编辑器扫描串行化**：`$G --headless --path . --editor --quit` 全项目同时只能跑一个；新增 class_name（FxParticlePool、player_aura 等）的 Agent 改完立即扫，其他 Agent 波次闸门处统一扫。
5. **CHANGELOG 冲突**：追加式，新的在上；并行 Agent 撞车保留两条即可，下波闸门时顺手理序。
6. **T-2.5 的屏幕微亮脉冲**若需改 `GameManager.gd`（热区），拆成独立微任务放到 Wave 2 结束后串行窗口做，或直接用现有 `pulse_damage_vignette` 签名不改 GameManager。
7. **每个 Wave 结束设闸门**：core 基线 + 该波全部专项 Check + 编辑器目检一次通过，才开下一 Wave。

### 11.5 原始线性顺序（单 Agent 备用）

```
T-0.1→0.2→0.3→0.4 → T-1A→1B→1.5 → T-2.1…2.8 → T-3.1→3B→3.3→3.5→3.6
→ T-4A→4.2→4.3→4.5 → T-5.1→5.2→5.4 → T-6.x
```
