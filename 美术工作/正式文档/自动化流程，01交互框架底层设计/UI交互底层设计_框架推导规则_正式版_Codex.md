# UI交互底层设计：框架推导规则

> 本文定义 RPG、ORPG、MMORPG 系统界面的信息结构声明、页面归并、模板推导、组件需求和越界规则。尺寸、视觉和技术实现分别由 UI 出图规范与技术规格拥有。

## 1. 决策模型

UI帮助玩家确认处境、获取信息、收窄目标、判断后果、执行操作并获得反馈。界面长相是信息结构的空间投影，不是框架分类依据。

```text
页面
= 承载层
+ 收窄链
+ 呈现区域集合
+ 焦点规则
+ 页面输入模式
+ 逐操作生命周期
```

原始声明是唯一权威输入。W模板键只用于索引已冻结的空间模板，不代替需求字段。

以下口径作废：按两栏、三栏、网格等长相选框架；把查看、比较、配置当互斥类型；用单一轻重后果推出确认与反馈；一系统只分析一行；用7±2限制页签；用最高操作档合并页面；使用混合了承载层的F0～F7编号。

## 2. 信息结构声明

一个系统包含多条玩家任务路径。任务路径是最小分析单位，页面与系统壳是归并结果。

### 2.1 系统与任务定位

| 范围 | 必填字段 |
|---|---|
| 系统 | `systemId`、`informationDomain`、`entrySummary`、`taskIds`、`sourceRefs` |
| 任务 | `taskId`、`playerGoal`、`triggerSource`、`usageContext`、`hostLayer`、`objectSetId`、`sourceRefs`、`gapState` |

资料不足统一记录 `【缺口：具体缺什么】`，AI不得补写玩法口径。承载层由AI建议、人工确认，不能只根据触发源猜测。

### 2.2 收窄链

每个父子选择级或筛选器记录：

`levelId / parentLevelId / objectSetId / cardinalityMin / cardinalityMax / namingMode / recognitionMode / selectionMode / relationMode / targetLevelId / updateFrequency / defaultSelectionPolicy / sortPolicy / pagingPolicy / selectionPersistence`

深度只数父子链上的分类级和对象级；正交筛选挂在 `targetLevelId`，不增加深度；向导步骤不计深度。项目采用深度不超过3的护栏，出现第4级时先重划信息架构。只有一个选项的父子级应合并或记录人工例外。

选择形式只在此定义：

| 对象特征 | 形式 |
|---|---|
| 少量、稳定、互斥、频繁切换 | 页签 |
| 主要靠名称与摘要辨认 | 列表 |
| 同质且主要靠图形、品质或外观辨认 | 格阵 |
| 多个正交条件共同缩小对象集 | 筛选器 |
| 父子层级需要展开和收起 | 树形选择 |
| 位置、连接或路径本身是主要信息 | 关系空间视图 |

“少量/大量”的阈值必须结合文字长度、可用宽度、频率和实机可读性，在样板中冻结为【起始值】。分页、滚动和筛选由对象规模、显示容量与交互要求决定，不由格阵自动推出。

### 2.3 呈现、焦点与输入

`presentationFlags` 是 `{current, compare, predict}` 的非空子集：

- `current`：当前事实、对象或配置；
- `compare`：候选、替代方案或差异；
- `predict`：尚未提交的预计结果。

三个标志可以同时存在。创建类流程可以只有 `predict`。大图、缩略图和只读关系摘要属于当前详情，不属于预测。

焦点字段为：`persistentSubject / focusSubjectId / subjectRole / simultaneousObjectCount / detailGroupCount / longTextBlockCount / realtimeRequirement`。只有持续可见对象本身是任务主体时才令 `persistentSubject=true`；浏览中随选择变化的大图不算。

页面 `inputMode` 只允许：

| 取值 | 含义 |
|---|---|
| `none` | 纯查看 |
| `discrete` | 单次动作表达完整意图 |
| `compose` | 多个输入共同构成结果，配置本身是主要任务 |

操作的局部参数不改变页面输入模式。页面聚合时，存在 `compose` 任务则为 `compose`，否则有离散操作为 `discrete`，其余为 `none`。

### 2.4 逐操作生命周期

每个 `actionId` 单独记录：

`targetObjectSetId / preconditions / parameters / costs / overwriteScope / reversible / predictRequired / commitPolicy / executingState / successFeedback / partialSuccessFeedback / failureFeedback / postActionState`

不保存统一的 `consequenceLevel`。代价、可逆性、覆盖范围、提交方式和反馈方式分别声明；确认、结算、Toast和结果页是操作生命周期或承载附件，不是主框架类型。

## 3. 承载层

| 编号 | 承载层 | 判据 |
|---|---|---|
| S1 | 常驻HUD层 | 正常玩法中持续存在，承担高频扫视和快捷操作 |
| S2 | 一级系统面板层 | 玩家主动打开的主要功能面板，集中阅读与操作 |
| S3 | 全屏流程层 | 连续流程中接管主要注意力，由多个步骤页面组成 |
| S4 | 模态附件层 | 阻断原任务并占有焦点，处理或取消后返回 |
| S5 | 瞬时提示层 | 不阻断原任务、不形成独立任务 |

S1～S3是主承载层；S4、S5是外挂层，不占主框架名额。S4可承载缩微W工作区。S5的悬停离开、定时消失或状态变化策略分别声明。项目不默认存在右键菜单。

逻辑层级决定收窄关系，视觉槽位决定组件规格。系统壳主导航使用 `TAB1`，页面内导航或筛选使用 `TAB2`或对应组件；下级页签不能因上级缺席而自动提位。

## 4. W模板键与推导

W模板键是高频坐标簇索引，不是需求分类公理。

| 键 | 名称 | 典型特征 | 主要区域 |
|---|---|---|---|
| W1 | 直接状态 | 无集合收窄，呈现当前事实 | 状态、说明、操作 |
| W2 | 文字集合—详情 | 终级对象主要靠文字辨认 | 列表、详情、操作 |
| W3 | 图形集合—详情 | 终级对象主要靠图形辨认 | 格阵、详情及声明要求的筛选、分页或滚动 |
| W4 | 主体持续展示 | 唯一对象或槽位对象持续可见 | 主体、槽位、属性、操作 |
| W5 | 并列比较决策 | 比较是主要决策条件 | 当前、候选、差异、操作 |
| W6 | 配置—预测 | `pageInputMode=compose` | 输入配置、基线、预测、提交 |
| W7 | 关系空间 | 位置、连接或路径本身是主要信息 | 关系画布、节点、连线、路径、局部详情 |

W2与W3在需求层同属集合—详情，因列表与格阵的区域和组件组合不同而保留两个模板键。普通可点击或拖动格阵不是W7；离开原拓扑后信息或操作语义会丢失时才属于W7。

主模板键按顺序推导：

1. 关系空间为主要信息 → W7；
2. `pageInputMode=compose` → W6；
3. 并列比较为主要决策 → W5；
4. 任务主体持续可见 → W4；
5. 集合收窄且终级为列表 → W2；
6. 集合收窄且终级为格阵 → W3；
7. 其余 → W1。

命中只确定基础骨架。`current`、`compare`、`predict`继续生成当前区、候选/差异区和预测区，任何标志不得因模板优先级丢失。S4缩微工作区沿用同一顺序，但标记 `attachment=true`，不进入主模板闭集统计。

## 5. 任务归并

```text
任务路径 → 页面 → 系统壳
```

任务路径同时满足六条时才能自动归并为同一页面：

1. `objectSetId`相同；
2. 收窄链相同或共享稳定前缀；
3. `hostLayer`相同；
4. `usageContext`兼容；
5. `focusSubjectId`兼容；
6. 合并后没有两个任务主体同时争夺主工作区。

能判断时，页面取呈现标志、区域能力和操作集合的并集；存在歧义时填写 `groupDecision`，记录候选方案、影响与人工决定。

同一信息领域且入口关系稳定的页面可以归入同一系统壳，但不自动决定页签层级、方向和位置。信息领域、承载层或入口语境不同则拆为独立面板。

## 6. 同一规则使用两次

### 6.1 建库：造模具

```text
SystemInventory
→ TaskDeclaration
→ PageAggregate
→ TemplateManifest
→ RegionSpec
→ ComponentDemand
→ ValidationReport
```

全部已知和规划中系统逐任务声明并归并；实际占据的S/W组合和附加标志形成项目模板闭集；全部区域的组件需求取并集形成首批组件清单。没有系统命中的模板不自动进入首批。W7命中时先做专项技术探针。

### 6.2 量产：用模具

```text
TaskDeclaration
→ PageAggregate
→ 命中TemplateManifest
→ UISpec
→ 交互稿与原型
→ 组件拼装定妆与资源缺口
→ UI代码
→ ValidationReport
```

`UISpec`至少记录：`pageId / regionId / templateKey / componentId / contentSlot / stateSet / dataSourceRef / navigationTarget / layoutConstraint`。

量产期不得自行发明框架或近似组件。闭集不能表达时，AI必须报告原始缺口、现有模板缺失区域、能否重划信息架构、扩库需要的区域/组件/状态/校验及其影响；人工批准后增量重跑建库流程。

## 7. 组件需求与职责

组件需求由全部 `RegionSpec` 取并集生成：

- 系统壳：外框、标题、背景、关闭和分隔结构；
- 收窄：页签、列表项、格子、筛选、分页、滚动和树形选择；
- 呈现：当前状态、详情、主体展示、候选比较和预测结果；
- 操作：主操作、次操作、危险操作、禁用状态和局部参数；
- 反馈：Tooltip、Toast、状态浮字、确认与结果附件；
- 数据状态：空、锁定、未解锁、加载、失败、材料不足和条件不足。

组件目录未登记的能力必须生成缺口报告。尺寸、颜色、状态轴、切图和安全区只由公共组件目录与视觉规范定义。

## 8. AI、人工与机械校验

AI负责提取任务、生成声明候选、执行判定表、提出归并候选、拼装模板组件、生成UISpec和代码并执行机械校验。人工负责玩法口径、承载层、归并歧义、提交与反馈、视觉观感、实机结果和闭集扩充。

人工修改必须回填结构化文件并重新校验。截图、聊天和口头决定不能代替声明或 `groupDecision`。

最低校验要求：

- 声明必填标识存在且引用有效；`presentationFlags`非空；收窄深度可复算且不超过3；筛选器有目标层级；每个操作分别声明提交、执行中、反馈和后置状态。
- 相同声明必须推出相同页面聚合与模板键；模板键不得覆盖呈现标志；比较、预测、持续主体和配置输入必须生成对应区域。
- 同页归并通过六条条件或有人工决定；原型不得增加声明之外的层级、操作和导航；区域能追溯到 `RegionSpec`。
- S/W组合、附加标志或 `componentId` 不在闭集时停止量产；扩库必须同时补模板、区域、组件与校验。

## 9. 信息结构声明模板

每个系统复制一份；每条任务路径复制一次“任务路径”部分。带“推导”的字段不手填。

### 9.1 系统信息

| 字段 | 填写值 |
|---|---|
| `systemId` | |
| `informationDomain` | |
| `entrySummary` | |
| `taskIds` | |
| `sourceRefs` | |

### 9.2 任务路径

| 字段 | 填写值 |
|---|---|
| `taskId` | |
| `playerGoal` | |
| `triggerSource` | |
| `usageContext` | |
| `hostLayer` | `S1 / S2 / S3` |
| `objectSetId` | |
| `sourceRefs` | |
| `gapState` | `none / 【缺口：……】` |

收窄链逐级填写：

| `levelId` | `parentLevelId` | `objectSetId` | 数量范围 | `namingMode` | `recognitionMode` | `selectionMode` | `relationMode` | `targetLevelId` | 刷新/默认/排序/分页/保持 |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | |

呈现与输入：

| 字段 | 填写值 |
|---|---|
| `presentationFlags` | `current / compare / predict`非空子集 |
| `persistentSubject` | `true / false` |
| `focusSubjectId` | |
| `subjectRole` | `unique / slot / selectedItem / none` |
| `simultaneousObjectCount` | |
| `detailGroupCount / longTextBlockCount` | |
| `realtimeRequirement` | `none / onOpen / realtime` |
| `inputMode` | `none / discrete / compose` |

操作表：

| `actionId` | 对象与前置 | 参数 | 代价与覆盖 | 可逆 | 要求预测 | 提交与执行中 | 成功/部分成功/失败 | 后置状态 |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

### 9.3 页面归并与推导结果

| 字段 | 填写或推导值 |
|---|---|
| `candidatePageId / taskIds` | |
| 六项归并条件 | `true / false / unresolved` |
| `groupDecision` | `autoMerge / splitPage / splitPanel / 【待人工拍板】` |
| `pageId / systemShellId` | 推导 |
| `pageInputMode / presentationFlags / narrowingDepth` | 推导 |
| `templateKey / attachmentFlags` | 推导 |
| `requiredRegionTypes / navigationSlot` | 推导 |
| `validationStatus` | `pass / warning / blocked` |
| `missingComponents / outOfClosureItems` | 推导 |
| `humanDecisionsRequired` | 推导 |

## 10. 冻结验收

规则层满足三条即停止继续分类抛光：

1. 原始需求无损存储；
2. 每个选择可以推导、复算和校验；
3. 每条规则只在一个权威位置定义。

下一步输入是完整系统清单。按任务路径运行第一次建库流程后，正式得到项目模板闭集、区域表和公共组件需求并集。
