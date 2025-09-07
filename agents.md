# 项目概述（仿《They Are Billions》的城市发展+防守）

**项目代号：** 丧潮城防（可更名）  
**类型：** 单机 RTS/城市建造/塔防混合  
**核心卖点：** 城市产业链与物流驱动 → 扩张定居点 → 动态感染威胁 → 高压防守高潮  
**目标平台：** PC（Win/macOS），后续可评估主机  
**引擎/版本：** Unity LTS（2022/2023 LTS）  
**渲染管线：** URP（性能优先）

---

## 一、核心玩法循环（Core Loop）
1. **采集与生产**：发现资源点 → 建立采集站 → 通过道路/传送带/运输车将资源送回 → 加工成中间品/成品。
2. **城市扩展**：建住房与公共设施 → 吸引/分配人口到岗位 → 扩建电网、水网与物流。
3. **情报与探索**：派侦察队/无人机 → 解锁高价值资源、遗迹科技与安全扩展区。
4. **防御与作战**：分层防线（城墙、炮塔、陷阱、机动兵）→ 处置游荡群与周期性尸潮。
5. **科技与优化**：研究所解锁新建筑、单位与效率加成 → 升级与重构生产线。
6. **危机应对**：疫情爆发、污染、停电、补给断裂、尸潮预警 → 指挥资源快速调度，临时加固。

**胜利条件（可配置）：** 存活到第N天/击败最终尸潮/修复并发射“净化装置”等。  
**失败条件：** 中心城核被感染或关键人口流失。

---

## 二、设计支柱（Design Pillars）
- **产业链深度**："一矿→多品→军需/民用"，形成取舍与瓶颈管理。
- **信息即资源**：雷达、哨所、侦察无人机提供威胁热力图，指导布防与扩张。
- **压力曲线可预判**：尸潮有节律但带随机扰动，玩家能计划但仍需临机应变。
- **决策与地形挂钩**： choke points、资源簇、污染风向影响城址与墙线设计。
- **可读性与沉浸**：夜色/雾气、警报、灯光、广播，构建“末日工业城”的氛围。

---

## 三、核心系统
### 1）资源与生产
- **基础资源**：木材、石料、铁、铜、硅、煤、原油、水、食物、人口、能量、研究点。
- **中间品**：板材、钢、电子元件、燃料、药剂、弹药、混凝土。
- **高级品/消耗**：炮塔弹链、无人机部件、医用包、净化滤芯。
- **产线建模**：
  - 建筑以**配方/效率/输入输出带宽**定义；
  - 物流支持 **道路车队** 与 **近距传送带/管线**（前期车队、后期混用）。
- **电力系统**：发电机组→变电站→供电范围；夜间照明消耗提高，停电引发瘫痪与安全风险。
- **污染与卫生**：工业污染扩散 → 通过净化塔/滤芯耗材治理；污染叠高降低民心与感染几率。

### 2）人口与岗位
- **人口类型**：定居者→工人→技师（教育/培训升级）。
- **岗位分配**：自动/手动优先级；关键岗位（电厂、医院、弹药厂）可锁定保供。
- **民心与需求**：食物多样性、居住舒适、医疗、安保覆盖影响效率与稳定。

### 3）防御与军备
- **防线层级**：木墙→石墙→钢筋墙；基础塔→穿透塔→火焰/爆破→轨道炮（终局）。
- **地形工事**：壕沟、铁蒺藜、地雷、诱导灯；门与路障实现快开/封锁。
- **机动单位**：步枪兵、机枪手、火焰兵、工兵（建造/修复/布雷）、医护、侦察、无人机操控员、载具（轻卡/装甲车）。
- **弹药与补给**：塔与部队消耗**弹药**与**维修件**；由后勤车辆自动补给。

### 4）感染者（AI 敌人）
- **类别**：游荡者、奔袭者、装甲尸（骨质硬化）、喷吐者、群领主（小Boss）、巨兽（Boss）。
- **行为**：声光吸引、路径拥挤避让、夜间活跃度提升、尸潮沿低防御价值路径选择。
- **特殊机制**：污染高区刷新率上升；尸群被火焰驱散但易引燃建筑。

### 5）世界与地形
- **程序化地图**：资源簇、河网/湖泊、废墟（战利品/危险），可设置生物群系（温带/沙漠/雪地）。
- **视野与天气**：雾昼夜、暴雨/沙尘/暴雪影响视距、命中率与发电效率。

### 6）情报与预警
- **威胁雷达**：根据侦察数据生成**热力图**与**预计行进路径**。
- **广播站**：通告尸潮倒计时（含不确定度），并提升士气。

### 7）科技树
- **分支**：基础工业、能源化工、医疗卫生、军备工程、情报后勤、城建美化。
- **研究点来源**：研究所（消耗电力与材料）、遗迹探索、剧情奖励。

### 8）任务与事件
- **主线**：构建净化网络、修复信标、最终防线决战。
- **支线**：难民车队救援、遗迹护送、污染泄露事故、黑市交易。

---

## 四、范围控制（Scope & MVP）
**MVP（~3-4个月预研 + 3-4个月制作）**  
- 1张中型地图（温带），基础资源6种，2层工业链；
- 基础房屋/发电/仓储/道路/车队/2种传送带；
- 4种防御塔、2级城墙、3种步兵；
- 简化污染与民心；
- 3类感染者（游荡/奔袭/喷吐）；
- 1条主线（存活到第30天、击退2次大潮）。

**v1.0（~+4-6个月）**  
- 全套工业与科技树、7+敌类、Boss一场；
- 多生物群系地图与天气；
- 事件系统/任务编辑；
- 高级防御与载具；
- 性能优化与本地化。

---

## 五、技术方案（Unity）
- **项目结构**：
  - `Assets/_Project/`：代码、ScriptableObjects、Prefabs、Art、Audio、UI。
  - 分层：**Runtime**（核心系统）/ **Content**（数据）/ **Tools**（编辑器扩展）。
- **架构建议**：
  - **数据驱动**：建筑、单位、配方、敌人全部用 **ScriptableObject** 配表；
  - **ECS/DOTS（混合）**：
    - 游戏对象可视用 GameObject + URP；
    - **逻辑密集**（资源流、群体AI、影响场）用 **Entities + Jobs + Burst**；
  - **事件总线**（Observer/Signal）解耦 UI 与系统；
  - **存档**：二进制 + JSON 索引；切块保存（区块化地图）。
- **寻路**：
  - 早期使用 **NavMesh + 动态障碍**（可段级烘焙）；
  - 大群体采用 **基于网格的A*** + **拥挤/流体引导（Flow Field）** 混合；
- **AI**：
  - 友军与敌军统一 **Utility AI**（效用曲线+打分）+ 行为树封装；
  - 感知：视距、声源、光照、气味/污染；
- **性能**：
  - LOD/烘焙灯光、GPU Instancing、合批、遮挡剔除；
  - 粒度化Update（Timer、FixedUpdate稀疏化）、区域休眠；
- **工具链**：
  - 地图与资源点的编辑器窗口、波次编辑器、科技树可视化、平衡性导出CSV。
- **美术与音频**：低多边形+体素风格可选；警报/环境音塑造压迫感。

---

## 六、制作里程碑（Roadmap）
**M0 预研（2-4周）**
- 原型验证：
  - 资源采集→生产→建筑用料→物流→发电链跑通；
  - 小规模敌群→墙塔→补给→夜间潮。
- 技术Spike：Grid+Flow Field、混合ECS、存档切块。

**M1 核心系统（6-8周）**
- 资源/产线/电力/污染基础版本；
- 物流（车队+带/管线）与仓储；
- 城防（墙/塔/门/陷阱）与基础敌类；
- 人口/岗位/简单民心；
- UI 初版与教练关。

**M2 内容扩展（6-8周）**
- 更多单位与塔、科技树1.0、事件系统；
- 程序化地图与天气；
- 性能与可视化优化；
- 首个完整关卡与30天生存目标。

**M3 打磨上线（4-6周）**
- 平衡、打磨、音画表现、本地化、QA。

---

## 七、风险与对策
- **系统过多导致耦合** → 数据驱动+事件总线，严格模块边界；
- **性能瓶颈（群体AI/寻路）** → DOTS/Flow Field；密度阈值触发更粗的群体代理；
- **平衡复杂** → 搭建自动化战斗模拟与经济回放；
- **学习曲线** → 强指引UI、预警系统、建议面板与蓝图建造。

---

## 八、美术与UI指引
- **信息层级**：顶部资源条→左侧建造栏→右侧告警/任务→底部单位控制条。
- **状态可视**：
  - 电力/污染/安保覆盖热力图；
  - 物流线路与堵点高亮；
  - 尸潮路径预测与危险等级。

---

# agents.md（AI 与单位规范）

> 本节可直接另存为 `agents.md`。面向程序/策划，定义 NPC/单位/敌人的通用数据结构、感知、决策与行为流程，以及与 Unity 实现约定。

## 目录
1. 术语与目标
2. Agent 类型与职责
3. 数据结构（ScriptableObject/组件）
4. 感知系统（Perception）
5. 决策系统（Utility AI + 行为树）
6. 导航与移动（Nav/Flow Field）
7. 交互与动作（Actions）
8. 状态机与事件
9. 性能与调试
10. 拓展与Mod接口

---

## 1. 术语与目标
- **Agent**：拥有感知、决策、移动与动作的实体（公民、士兵、运输车、无人机、感染者）。
- **Blackboard**：决策与行为共享的内存（目标、威胁、路径、携带物）。
- **Utility AI**：通过多个考虑因素计算得分，选择最优行动；支持冷却与并发限制。
- **行为树（BT）**：组织复杂动作序列（寻路→到达→交互）。
- **目标**：在**上千级活跃Agent**下保持稳定帧率与合理智能表现。

---

## 2. Agent 类型与职责
### 2.1 友方
- **公民（Citizen）**：居住/消耗，事件响应（疏散）。
- **工人（Worker）**：采集/基础加工/物流装卸。
- **技师（Engineer）**：高级工厂/电网维护/修复。
- **医护（Medic）**：救治→运输伤员→医院。
- **士兵（Soldier）**：巡逻/驻防/机动支援；武器、弹药消耗。
- **侦察（Scout/DroneOp）**：探索雾区、标注威胁。
- **运输车（Hauler/Truck）**：仓库↔建筑的资源配送。
- **无人机（Drone）**：短程空运/照明/诱导。

### 2.2 敌方（感染者）
- **游荡者**：向声光源/气味吸引；成群聚集。
- **奔袭者**：优先追击露天单位与薄弱点。
- **喷吐者**：远程酸液，克制高墙/密集阵地。
- **装甲尸**：高护甲抗穿透。
- **群领主/巨兽**：提供光环与集群指引。

---

## 3. 数据结构
**ScriptableObject（SO）定义**
```text
AgentArchetype : ScriptableObject
- Id : string
- DisplayName : LocalizedString
- Faction : {Friendly, Hostile, Neutral}
- Role : enum (Citizen, Worker, Engineer, Medic, Soldier, Scout, Hauler, Drone, Zombie_Walker, ...)
- Stats :
    - MaxHP, MoveSpeed, SightRange, HearingRange, NightModifier
    - Attack: Dmg, Rate, Range, Type
    - Armor, Resistances{Fire, Acid, Ballistic}
- Inventory : Capacity, AllowedItemTags
- Behaviors : UtilityConsiderations[], DefaultBT
- Sensors : SensorDefs[]
- Cost : RecruitCost / SpawnRule
- VFX/SFX : Prefabs/Clips
```

**组件（MonoBehaviour/Authoring）**
```text
AgentAuthoring
- Archetype : AgentArchetype
- TeamId
- SpawnOnStart

AgentBlackboard (IComponentData)
- TargetEntity
- TargetPos
- ThreatLevel
- CurrentTaskId
- PathHandle
- CarryItemId, CarryAmount
- IsNight : bool (环境系统写入)

Needs (IComponentData) [友方]
- Hunger, Fatigue, Morale

Ammunition (IComponentData) [战斗单位]
- AmmoType, CurrentAmmo, ReserveAmmo

ZombieInstinct (IComponentData) [敌方]
- AggroRadius, ScentBias, LightAttraction
```

**数据来源**：全部 SO 可视化编辑；运行时生成 DOTS 数据（Baker/Conversion）。

---

## 4. 感知系统（Perception）
- **传感器类型**：
  - 视野（FOV锥形+遮挡）；
  - 听觉（基于声源事件的半径衰减，炮塔/枪声/车辆）；
  - 光照（夜间灯光对敌吸引/对友提升命中）；
  - 气味/污染（持续场，对感染者有吸引或避让）。
- **实现**：
  - 友方使用**事件驱动**与**区域查询**混合；
  - 敌方大规模使用**栅格影响场（Influence/Flow Field）**采样，避免逐体射线。
- **写入黑板**：`PerceivedThreats[]`、`ResourceNodes[]`、`BestCoverPos`。

---

## 5. 决策系统（Utility AI + BT）
**效用打分模型**（示例）
```text
Action: HaulToFactory
Score = Clamp01( w1*FactoryDemand + w2*CargoAmount + w3*Distance^-1 + w4*RoadCongestion^-1 ) * CooldownMask
```

**典型行动集合**
- 工人：采集、装卸、运输、修复临近、紧急支援、撤离。
- 士兵：巡逻、驻防、集火、拉扯、掩体、回补、救援。
- 医护：救治、搬运伤员、优先医治关键岗位。
- 运输车：补给路线、临时封路绕行。
- 感染者：朝最大吸引值流动（声/光/气味/低防御价值）。

**行为树模板**
```text
Selector
  ├─ Emergency
  │   └─ If(UnderAttack) → MoveTo(Cover) → CallReinforcement
  ├─ TaskAssigned
  │   └─ GoTo(Target) → Interact(Workspot)
  └─ Idle
      └─ Patrol/Loiter → Report
```

**黑板键规范**
- `TargetEntity`, `TargetPos`, `ThreatLevel`, `TaskId`, `AmmoLow`, `WoundedNearby`, `RoadBlocked`。

---

## 6. 导航与移动
- **路径层级**：
  1) **全局**：基于格网的 Flow Field/多源最短路（尸潮/物流）；
  2) **局部**：NavMesh + 动态避让（RVO/Unity Local Avoidance）。
- **门与路障**：门状态写入导航层（开→低权重；关→阻断）。
- **拥挤处理**：
  - 低频全局重算 + 高频局部让行；
  - 车队具有道路优先权，步兵让行。

---

## 7. 交互与动作（Actions）
- **通用接口**：`IAction`（Start/Update/Cancel/Complete）。
- **动作示例**：
  - `Gather(resourceNode)`、`Load(stockpile, item)`、`Unload(building, item)`；
  - `Attack(target)`（弹道/射线/抛物）与 `Reload`；
  - `Heal(target)`、`Repair(structure)`；
  - `Build(blueprint)`、`PlaceMine`、`OpenGate`。
- **动画/音效**：Action 发事件 → 绑定动画器与音频控制器。

---

## 8. 状态机与事件
- **轻量状态机**：`Idle` / `Moving` / `Working` / `Combat` / `Flee` / `Downed` / `Dead`。
- **全局事件**：`OnAlarm`、`OnWaveIncoming(T-分钟)`、`OnPowerOutage`、`OnInfectionOutbreak`；
- **任务系统**：Job/Task 队列（优先级、前置条件、资源锁）。

---

## 9. 性能与调试
- **批处理**：DOTS Job 化感知与打分；按区块（Chunk）分帧处理。
- **可视化**：
  - 调试面板：效用分布柱状图、决策日志、感知射线开关；
  - 热力图：威胁、污染、物流拥堵、尸潮预测。
- **降级策略**：
  - 远处友军使用“影子代理”仅保留位置/状态；
  - 敌群合并为群体单元进行近似计算。

---

## 10. 拓展与 Mod 接口
- **数据**：SO 表支持外部 JSON/CSV 导入；
- **脚本**：Lua/C# 热更钩子（可选）；
- **编辑器**：行为树/波次/科技树可视化编辑。

---

## 附：命名与目录规范（示例）
```
Assets/
  _Project/
    Runtime/
      Agents/
        Scripts/ (IAction, UtilityAI, Sensors, BT)
        Authoring/
      Systems/
        Economy/, Combat/, Logistics/, World/
      UI/
    Content/
      SO/
        Agents/, Buildings/, Recipes/, Enemies/
      Prefabs/
    Tools/
      MapGen/, WaveEditor/, TechTree/
```

> 本稿为第一版蓝图。下一步建议：先做 **MVP灰盒原型**，验证“资源→生产→电力→物流→建墙→小潮”闭环与性能上限。