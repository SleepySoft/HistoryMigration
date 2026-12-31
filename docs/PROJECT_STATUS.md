# Project Status

在迁移仓库中，本机默认启动时，**打开文件** 会列出 `History/depot` 下的资料，不自动加载。指定文件、`--library-dir`、`--allow-root` 或其他监听地址时，仅使用显式配置和个人资料库。

网页工作台通过 [HistoryTimeline 公开 API](../UniversalHistory/docs/spec/how/22-history-timeline.md) 使用时间轴。坐标、分轨、绘制、准星和增量更新由控件负责，工作台管理文件、编辑、网络和布局持久化。可直接打开[离线双实例示例](../UniversalHistory/universal_history/service/web/history-timeline/demo.html)。

时间跳转（G）支持年份、日期、时段和相对当前年的导航，可保持缩放。刻度和准星以万、千万、亿或英文 K、M、B 表示长年份。时间解析接口支持带单位的固定年份，原文保持不变。

网页打开文件时默认定位主要时段。按 Home 返回，按 Ctrl+0 查看全部时段。各线索分别判断时间范围，远离主体的少数时间端点只影响初始取景，数据和分轨保持完整。

[Web 时间轴压力测试](../UniversalHistory/experiments/web_stress/README.md)覆盖旧库样本和最多 5 万条合成记录，分别测量平移、缩放、导入与实时增删。工作区用 UUID 索引加速加载，网页按可视时间范围和缓冲区排布单点，复用持续事件分轨与近期缩放方案。频繁编辑的 YAML 建议每文件约 500 条，接近 1,000 条可考虑拆分，详见[单文件规模建议](../UniversalHistory/docs/file-access.md#单文件规模)。

[地理视图](../UniversalHistory/docs/spec/how/23-history-map.md)支持浮动、并排、仅地图和仅时间轴。可按准星年份查看地名与历史图层，框选或绘制区域建立地域线索。默认离线地形，现代街道需联网。自建图层保存在当前站点的浏览器中，可导出 GeoJSON。内置清代地名与示意路线，精确历史疆域需要另行导入。

在 **打开文件** 中依次打开 `China_CN/清朝史` 下的两份 JSON，直接编辑原文件。[清朝史阅读框架](../History/depot/China_CN/清朝史/)从 1583 年建州起兵至 1912 年清帝退位，分为 160 条事件和 47 位人物两个 JSON 文件。可按主次和主题筛选，也可直接阅读[带来源和人物关联的编年表](../History/depot/China_CN/清朝史/阅读表.md)。本批尚待原典复核。

[明朝史试编](../UniversalHistory/examples/ming/)含 50 条待复核记录，可用于检查单点挂靠和多线对照。[递归研究技能](../UniversalHistory/SKILL/history-research/SKILL.md)从一个事件或年代出发，先梳理有出处的主线和转折，再按节点编号展开支线。默认交付阅读草稿，保留未决问题和续查入口。[历史对象模型](../UniversalHistory/docs/spec/how/18-object-model.md)区分现有记录、已支持的阶段挂靠与规划中的证据和实体关系。

[正文与 YAML 标注方案](../UniversalHistory/docs/spec/how/19-document-yaml.md)已支持独立 YAML、Markdown 或 TXT 正文与同名 YAML 配对。原文和事件分别保存，一篇文章可标注多条事件。

[旧库时间解析对照](../UniversalHistory/experiments/time_trial/README.md)覆盖 480 条时间字段和 60 段原文，另有 18 项历法核验。试验不改变工作台解析行为。

[时间表达式离线原型](../UniversalHistory/experiments/time_expressions/README.md)演示缺失依据时保留原文、补充后重新求值、冲突时阻止下游误用。原型与工作台共享基础解析器。

[ADR-0001](../UniversalHistory/docs/adr/0001-historical-time.md) 已采纳[历史时间设计](../UniversalHistory/docs/spec/how/20-historical-time.md)，保留原文和标准表达式，按需求解为 JDN 时间对象，在现有时间轴混排。已接入网页、YAML、REST 和实时更新。可打开[时间表达示例](../UniversalHistory/examples/time-expressions.yaml)试用。旧库 480 条时间字段中 427 条可求解，53 条待解。当前支持 EDTF 子集，年号依赖显式历表依据。

## 当前阶段

UniversalHistory 只交付 FastAPI 后端和 Canvas 网页。运行与操作见 [README](../README.md)。原桌面入口、Qt 渲染和界面、翻译、专属测试及打包配置保存在 `UniversalHistory/recycled/`，不参与包发现和常规测试。History 保持旧版参考用途。

- Workspace 使用实例级 Python 回调，WebSocket 在所属事件循环发送变更。后端无需 Qt。
- [网页布局](../UniversalHistory/docs/spec/how/07-layout.md) 使用同一套算法处理平移、缩放和 Live 变更。持续事件的标题在可视段内居中，单点按比例显示圆点或引线标题。密集记录通过计数标记展开，支持单点标题拖动和手动固定轨道。每条线索最多缓存 32 组缩放及容量组合。文件线索的[轨道归属](../UniversalHistory/docs/spec/how/21-layout-files.md)独立保存，默认布局自动更新，命名副本手动保存和载入。刷新页面后恢复默认布局并重算像素位置。
- 时间轴保留双侧多 Thread、横纵切换和权重设置。分隔条与时间轴可拖动，绘制和空白处命中共享分区坐标。
- 准星提示以两行显示事件时间、摘要、准星日期和进度或同期事件。按住 Shift 以每条线索一行对比。提示在画布内自动换侧。
- 文件库支持本地目录浏览、空文件创建、设备导入、GitHub 与 [发布 API](../UniversalHistory/docs/file-access.md)。全局新建明确选择目标，线索内新建自动带入绑定路径。设备和网络导入编辑副本。
- 索引、详情、正文分层加载。网页写入先保存后更新内存，避免冲突时显示为已保存。公开网络目录需要支持 CORS，未实现远端写回与鉴权。
- 网页按来源建立线索。视图菜单可独立切换线索背景色和轨道分隔线，横纵布局都支持，偏好保存在浏览器中。持续事件按时间区间占轨，色块和点击范围共用左闭右开边界，无最小绘制宽度或额外间距。同精度的明确交接日期按同一边界绘制，自动布局优先将连续时段放在同一轨道。单点标题独立避让。纵向模式按字高布局，标题和线索文件名正立竖排，刻度数字分组显示。桌面特有交互需逐项对照 [旧版功能矩阵](history_legacy_spec/what/99-status-matrix.md) 验收。旧数据中已发现记录拆分和公元 1 年缺失问题，仍需单独处理。
- [Agent 录入技能](../UniversalHistory/SKILL/universal-history-entry/SKILL.md) 已随服务打包。支持单文件批量预览、追加、重试去重与磁盘冲突拒绝。单个 ISO 日期在 .his 回读时使用与录入一致的解析方式。

- Browse 支持全文检索、无日期筛选和同标签查找。Write 可以只写 Markdown。AI 分析由用户手动触发，需配置 UH_AI_URL、UH_AI_MODEL 和可选的 UH_AI_KEY。详见[资料与复合事件设计](../UniversalHistory/docs/spec/how/17-historical-evidence.md)。

- [旧库事件提取试验](../UniversalHistory/experiments/history_extraction/README.md) 只读扫描 14 个历史文件，逐条核对 12 条记录的 29 个片段，比较人物提取方法和跨来源关联。

- [nodegoat 与 Gramps Web 替代性评估](ALTERNATIVES.md) 记录了交叉引用、时间轴组件实测及原文件工作流的差异。

- 顶栏可即时切换简体中文和英文。首次使用跟随浏览器，手动选择保存在当前站点。切换语言不修改史料、文件名或 API 字段。

- [独立命令脚本](../UniversalHistory/SKILL/universal-history-entry/scripts/uh.py) 支持文件定位、检索、摘要与正文回读、日期解析和批量录入。服务通过 `/api/agent/cli` 分发脚本，`/api/agent/search` 支持分页与时间范围过滤。网页可用 `/?year=211&years=46` 指定初始年代及跨度。
- 网页通过 WebSocket 增量合并新增、修改和删除。筛选只复查变动 UUID，Canvas 局部重绘，保留未变事件的轨道、视口、准星和草稿。Live 暂停后按差异恢复。断线或积压过多时校准索引，来源未变时继续复用分区。网页编辑提交携带记录版本，过期提交返回 409。

## 已完成

### 时间模型

- `JDNTimestamp` 使用微秒定点整数表示时间。
- 使用外推格里高利历和天文纪年。
- 提供 Python `datetime` 桥接与农历/干支桥接。
- `TickStepper` 可按像素密度选择时间刻度。

### 数据与格式

- `Event` 承载 UUID、source、起止时间和标签。
- `EventIndex` 承担轻量渲染索引。
- `Workspace` 聚合多个 source，并提供增加、更新、删除、查询和信号通知。
- `.his` 解析器已移植进 `universal_history/parsing/`（P4）：TokenParser / LabelTagParser / HistoryRecord / HistoryRecordLoader / 自然语言时间 / 中文数字转换；行为与旧版逐字一致，并修复旧版解析缺陷 #1/#2/#3/#4/#5/#6/#7/#9（`decimal_year_to_tick` 补实现、重复 label 合并、断链访问器、深拷贝、保序去重、加载失败可区分、目录加载过滤 `.his`）。
- `HisFileAdapter` 可读取 `.his` 文件，并把编辑和删除结果写回原 source；加载失败抛异常并在 UI 弹窗反馈。
- 自然语言时间解析经 `chrono/history_time_adapter.py` 桥接为 `JDNTimestamp`。

### Agent API 与 Web 前端

- `JsonFileAdapter`（F9）：schema `universal-history/v1`，since/until 为 JDN 微秒整数；与 HisFileAdapter 共享 sha256 冲突检测。
- Agent API（F10）：FastAPI 服务端 `universal_history/service/`——REST `/api/schema`、`/api/sources`、`/api/events`（含标签/时间过滤与 index 形返回）、`/api/events/{uuid}`、`/api/parse_time`、`/api/files`、`/api/files/load` 与 `/api/sources/{source}/save`（仅限 `--allow-root` 暴露的服务端允许文件），POST/DELETE 事件；WebSocket `/ws` 广播全部 Workspace 信号；入口 `python -m universal_history.service`（加载 .his/.json/.yaml/.yml）。
- Web 前端（F11）：`service/web/index.html` Canvas 工作台与独立布局、绘制和同步脚本，提供 Thread 布局、平移缩放、悬停、LOD 刻度、横纵切换、菜单、Thread Manager、Filter、富事件编辑器（Form/Label Tags/dirty 确认）、右键编辑和快速录入；`Files…` 面板加载服务端允许的 .his/.json/.yaml/.yml 文件，编辑可写回对应允许文件；JS 历法换算与 Python 端逐点对拍一致（含 BCE、1582、闰日）。
- 部署打包（F12）：`packaging/universal_history.spec`（桌面端 windowed）与 `packaging/service.spec`（服务端 console）；pyproject 增 `service` extra、`universal-history-server` 入口与 package-data；两个 spec 均经真实 PyInstaller 构建验证，冻结服务端冒烟通过。

## 未完成

- 非 `.his`/JSON 持久化：数据库和远端写回仍是设计预留。
- 权限与协同：未实现 owner/visibility、proposal 或 review 模型；Agent API 暂无认证。
- 只读 / Web source 的保存拒绝逻辑（当前无此类 source 类型，登记为预留）。

## 桌面迁移历史

以下为归档时的桌面功能与历史验证记录，Qt 相关结论仅适用于归档实现。

### 桌面应用

- `TimelineView` 支持 Thread 布局、平移、缩放、悬停提示、双击编辑和右键菜单；方向键平滑滚动（P7）；绘制与命中按可见时间范围裁剪（P9）。
- 刻度轴 LOD 多层渲染（P9）：主/副刻度密度驱动淡入淡出（50–100px 淡入、100–300px 主刻度、>300px 淡背景层），缩放临界不再跳变。
- 支持左右两侧多 Thread、Thread share、横纵切换和适配当前数据范围。
- `EventEditor` 可新建、更新和删除事件，并写回 source；Apply 合并 labels，不再丢失 UI 未暴露字段（author、自定义标签）；「Label Tags」tab 提供全量 labels 直接编辑（P7）。
- `EventEditor` 带编辑变动标志（dirty flag）：切换记录 / New / Cancel / 关闭时，未保存内容提示 保存 / 放弃 / 取消。
- 保存冲突检测（P6）：sha256 指纹比对，磁盘被外部修改时弹「Overwrite?」确认，避免静默覆盖。
- Help / About 菜单真正实现（P7）；退出确认框恢复（closeEvent）；移除 Thread（右键菜单与 ThreadManager）仅提示关闭。
- i18n：`i18n.py`（JSON 翻译器 + Qt 标准按钮目录）、`translations/zh_CN.json` 全量文案（P11 补齐）、`--lang` 参数与 `UH_LANGUAGE` 环境变量。
- `FilterDialog` 可按 source、focus label、包含/排除标签和时间范围筛选；`.hisfilter` 预设存取（utf-8，P7）。
- `ThreadManagerDialog` 可调整 Thread、方向、份额和轴偏移。
- 自然语言时间支持「世纪」区间（P8）：「21世纪」「公元前3世纪」「七世纪」解析为整世纪区间；顺带修复 400 年周期闰年末日（1600/2000/2400-12-31）回读错误。
- 农历 `from_lunar` 支持闰月（P10）：lunar_python 负数月份约定 + 回读校验，不存在的闰月报错。
- 悬停实时提示（F1 + #39 定稿）：自绘十字线 + 跟随光标的浮动信息框（恢复旧版机制）——光标处时间 `(y/mm/dd)` 常显；悬停事件时追加摘要，持续事件带光标年 `(N/M)` 进度与起止区间；拖动时隐藏、可开关。
- 时间轴中心编辑增强（F2/F3/F4）：右键 New event 预填点击处轴时间（T5-1）；保存后视图自动跳转到事件（T5-2，已在屏内不动）；单击事件在右侧 Event Details 面板展开完整正文（T5-5，`itemClicked` 信号实发，点击/拖拽按位移阈值区分）。
- 非模态侧边编辑器 `EventEditorDock`（F5，T5-3）：编辑时时间轴保持可见可操作；隐藏 dock 保留未保存内容，显式关闭按 dirty flag 提示。
- 快速录入 `QuickEntryDialog`（F6，T5-4）：标题 + 自然语言时间一步成事件，位置感知预填。
- BCE 天文纪年日期控件 `AstroDatePickerDialog`（F7）：编辑器 Calendar 对超 Qt 公元 1-9999 范围的日期路由到自绘年/月/日控件（0=公元前1年）。
- 刻度轴时/分/秒层级与三级显示降级（F8）：Hour/Minute 层级注册；史前仅年份、远古 BP 格式。

### 历史验证

在 2026-09-18 使用 Python 3.11 和独立虚拟环境安装 `PyQt6`、`lunar_python` 和 `requests` 后执行：

```bash
QT_QPA_PLATFORM=offscreen python -m unittest discover -s tests -v
```

**2026-09-18 复核与修复**：在干净虚拟环境（PyQt6 + lunar_python + requests）中复跑曾发现 `test_his_adapter.test_load_example_file` 失败——`tests/test_his_adapter.py:16` 路径多拼一层 `..`（与 known-issues #5 的硬编码路径假定同源），已修复。同日完成两轮批量修复：

- P1：编辑器 labels 合并修复（#26）、真实数据锁定测试、i18n 骨架、dirty flag 与确认提示、退出确认恢复；
- P2：时间层（#9–#12、#14、#15）、渲染层（#17、#18、#21–#25）、UI 层（#27、#30、#31、#33）修复；新发现并已修复 ISO 时间格式被旧解析器误解析的回读缺陷（#35）；剩余对话框 i18n 文案补齐。
- P4：`.his` 解析器移植进 `universal_history/parsing/`，sys.path 注入全部移除；顺带修复旧版解析缺陷 #1/#2/#3/#4/#5/#6/#7/#9；新增 20 个解析器回归测试（`tests/test_parsing.py`）；锁定计数不变（example 6、China_CN 8 文件/248、World_CN 6/235）。
- P5：模型层修复（#1–#4）——`source_removed` 信号、upsert 单信号、重复 uuid 拒绝、EventIndex 谓词补齐；新增边界测试 `tests/test_workspace_boundaries.py`。
- P6：保存冲突检测（#6）——`HisFileAdapter.save_file(force=False)` sha256 指纹比对 + `SaveConflictError`，UI 弹「Overwrite?」确认。
- P7：UI 补全——Help/About、事件编辑器「Label Tags」tab、`.hisfilter` 预设存取、方向键平滑滚动（`tests/ui_tests/test_p7_features.py`）。
- P8：「世纪」区间解析改进（旧版「世纪→00」粗糙替换移除，支持中文数字世纪）；顺带修复旧版继承的 400 年周期闰年末日回读 bug。
- P9：渲染层——刻度 LOD 多层淡入淡出（#16）、绘制/命中可见性裁剪（#19）（`tests/render_tests/test_tick_layers.py`）。
- P10：农历 `from_lunar` 闰月修复（#13）。
- P11：i18n 中文文案全量补齐（含 Help/About 长文本与保存冲突对话框）。
- F1–F4：悬停进度提示（后于 #39 定稿为自绘十字线 + 浮动信息框）；T5-1 位置感知新建、T5-2 保存后视图跳转、T5-5 单击详情侧边面板（`tests/ui_tests/test_details_panel.py`、`test_position_aware_create.py`、`tests/render_tests/test_reveal_time.py`、`test_hover_overlay.py`）。
- F5–F8：T5-3 非模态侧边编辑器、T5-4 快速录入、BCE 天文纪年日期控件、刻度时/分/秒层级与三级显示降级——known-issues #32/#34 清零，T5 全绿。
- F9–F11：JsonFileAdapter（schema `universal-history/v1`）；Agent API（FastAPI REST + WebSocket，`tests/test_agent_api.py`、`tests/test_service_files.py`）；Web 前端（桌面级单文件 canvas，JS 历法换算与 Python 端对拍一致，服务器冒烟通过）。
- F12：PyInstaller 打包配置（`packaging/` 两个 spec，均实际构建验证；冻结服务端 `/` 与 `/api/sources` 冒烟 200）。

```bash
QT_QPA_PLATFORM=offscreen python -m unittest discover -s tests -v
```

结果：216 个测试全部通过（F12 后）。

### 历史设计裁决（记录于 UniversalHistory/docs/spec/）

1. **Track 是正式概念层级**：Thread > Track > Item，Track 的轨数公式、分配顺序、末轨兜底属布局行为规格（`spec/how/07-layout.md` §0）。
2. **Index 是简化记录而非独立概念**：仅保留正文之外的摘要 + 指针，为减小传输尺寸而设计，由 Event 现场派生（`spec/how/04-models.md` §2）；旧版 .index 文件管线废弃。
3. **事件归属与文件管理重新设计**（不沿用旧版混乱）：事件恰好归属一个 source、归属可见、写回原 source、新建默认归属当前 Thread 绑定 source（`spec/how/14-event-ownership.md`）。
4. **以时间轴为主界面**：新建/编辑/删除从轴上下文发起，编辑器降级为轴的从属单事件对话框（`spec/how/15-timeline-centric-editing.md`）。
5. **未保存内容一律提示保存**（用户决策 2026-09-18）：编辑器引入编辑变动标志（dirty flag），凡有未保存内容的操作（切换记录 / New / Cancel / 退出）都提示并给出保存选项（保存 / 放弃 / 取消）；移除 Thread 仅解绑显示、不涉及内容变动，只提示是否关闭。
6. **全软件多国语言支持**（用户决策 2026-09-18）：接入 Qt 翻译体系（QTranslator / .ts），英文为源文案；退出确认恢复，文案经 i18n 提供。
7. **BCE 录入分两阶段**（用户决策 2026-09-18）：先保持自然语言文本 + Calendar 近期日期（日记场景）；自绘 BCE 年/月/日控件排期后期。
8. **旧版未完成项全量实现**（用户决策 2026-09-18）：Help/About、Label Tag Editor、filter 预设存盘（utf-8）、方向键平滑滚动、「世纪」解析改进为区间——**均已完成（P7/P8，158 测试全过）**；字段锁定保值与方向键已确认要做并补回归测试。

### 历史计划

1. ~~建立可脱离 sibling 仓库导入的解析器边界，评估将旧 `.his` 解析逻辑迁移进 `UniversalHistory` 或独立包~~ ✅ P4 已完成（2026-09-18）。
2. ~~为 `Workspace` 和 `HisFileAdapter` 补充保存冲突、空 source、重复 UUID 等边界测试~~ ✅ P5/P6 已完成（2026-09-18）。
3. ~~定义 Agent Service 的最小 JSON schema 和 UI 同步信号/事件流~~ ✅ F10 已完成（2026-09-18，`service/agent_api.py`，`spec/how/16-agent-api.md`）。
4. ~~引入 FastAPI/WebSocket 最小后端，复用 `Event`、`EventIndex` 和 `Workspace` 语义~~ ✅ F10/F11 已完成（2026-09-18，REST/WS + canvas Web 前端）。
