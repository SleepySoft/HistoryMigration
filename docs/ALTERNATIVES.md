# nodegoat 与 Gramps Web 替代性评估

## 决策

保留可分线、可对齐的时间轴和原文件工作流时，两者都不能直接接替 UniversalHistory。若研究重点变成人物、地点、来源和网络关系，且可以放弃原文件直接编辑，优先试 nodegoat。若核心是家谱及多人共享事件，优先试 Gramps Web。无需为了实现子项和交叉引用而先迁移整库。

## 证据范围

对照 History 608ea31 和 UniversalHistory 4303f16。克隆官方源码，在本机 Chrome 隔离测试了时间轴相关代码。没有建立用户账号、迁移数据库或把史料发送给第三方。Gramps Web 的 Docker 镜像拉取数分钟未完成后停止，nodegoat 未搭建 1100CC。两者均未做整站验收。下文的“未见”仅限所查版本的内置路径，未穷举插件和私有部署。

| 项目 | 检查的版本 | 主要依据 |
|---|---|---|
| nodegoat | [51cfdce](https://github.com/nodegoat/nodegoat/tree/51cfdcec168d40eb912e10696c4025fc74d17968) | [子对象](https://nodegoat.net/documentation.p/450.m/121/subobjects)、[年代可视化](https://nodegoat.net/documentation.p/450.m/79/chronological-visualisation)、[写入 API](https://nodegoat.net/documentation.p/450.m/103/store) |
| Gramps Web | [b62c874](https://github.com/gramps-project/gramps-web/tree/b62c874d42f637c804ca939e091f6e3611ff8ece) | [功能](https://www.grampsweb.org/features/)、[数据模型](https://github.com/gramps-project/gramps-web-docs/blob/main/docs/en/user-guide/data-model.md) |
| Gramps Web API | [794870a](https://github.com/gramps-project/gramps-web-api/tree/794870aae17c74fcdbb0152dab7ed262af05f2ca) | [架构](https://www.grampsweb.org/development/dev/)、事件及事务接口 |
| Gramps 核心 | [b3930ea](https://github.com/gramps-project/gramps/tree/b3930eae99a8048aa8060822aef8bef9a3732723) | 稀疏检出 gramps/gen/lib，检查 eventref.py、date.py 和导入器目录 |

## 替代条件

| 用途 | nodegoat | Gramps Web |
|---|---|---|
| 网页录入与资料归属 | 项目、对象类型与子对象可自定义。可配置史料、事件、人物及关系 | 家谱数据库，以人物、家庭、事件、地点和引证等对象为主 |
| 交叉事件 | 子对象有单一所属对象，可引用其他对象。需要共享的事件适合单独建为对象 | EventRef 将多个人分别以自己的角色连到同一事件 |
| 时间轴 | 对时间段内的子对象做计数、加权、相对与累计统计，可查看背后对象 | 横向缩放、事件点、密度、悬停预览、按人物或地点筛选。另有家谱寿命图 |
| 多线索对齐 | 未见按文件自由分区、持续事件条和跨线索准星组合 | 事件视图有一个活动筛选器。未见自由分区、跨线索准星或持续条标题跟随 |
| 文件及正文 | CSV 映射、外部资源与 API。未见原地编辑 .his 或 Markdown 原文往返 | 导入器和数据库工作流。编辑器支持部分 Markdown 风格输入，内部使用 StyledText |
| AI 与 Live | 有检索和模型相关模块及写入 API。未验证外部写入自动更新图表 | 有 AI 写入提案开关、事件和事务 API。组件支持替换数据。当前视图在 db:changed 后重取索引，未证实其他客户端写入能实时推送 |
| 运行代价 | [安装说明](https://github.com/nodegoat/nodegoat/blob/51cfdcec168d40eb912e10696c4025fc74d17968/SETUP.md)要求先部署 1100CC，再配置数据库、服务和任务 | 有[官方 Docker 部署](https://www.grampsweb.org/install_setup/deployment/)，需要处理家谱数据库、用户和导入 |

能通过 API 写入并不保证能保留本地文件归属、旧格式兼容、Agent 预览去重和增量更新。两者均未验证能直接满足这组要求。

## 组件复核方法

### Gramps Web

用 HisFileAdapter 读取 China_CN/楚汉时期事件.his 的 9 条数据，另一组使用三国时期事件、三国时期人物、中国朝代表共 175 条。把起始日按整数转换到 SDN，持续事件设为 MOD_SPAN，日期数组保存首尾日期。用旧库标题和原始时间模拟 profile。使用 D3 7 和 Chrome 运行前端的 [preprocessEvents](https://github.com/gramps-project/gramps-web/blob/b62c874d42f637c804ca939e091f6e3611ff8ece/src/views/GrampsjsViewTimeline.js#L16-L35)、[gcalendar](https://github.com/gramps-project/gramps-web/blob/b62c874d42f637c804ca939e091f6e3611ff8ece/src/gcalendar.js#L316-L322) 和 [Timeline](https://github.com/gramps-project/gramps-web/blob/b62c874d42f637c804ca939e091f6e3611ff8ece/src/charts/Timeline.js#L290-L310)，替换模块加载与主题依赖。

- 175 条中 80 条有跨度。渲染得到 175 个标记。将持续事件 dateval 的结束年份增加 10，再调用 updateEvents，所有 event-dot 的 SVG 路径不变。持续事件以三角标记表示，图上的宽度没有表达时长。底层保存结束日期与该视图的呈现能力需要分开评价。
- 楚汉组缩放一次后删除末项，其他 8 个标记路径保持不变。加回后 9 个路径全部还原。这里没有测标签重排、外部写入通知或整站重载。
- 用其自身 gregorianSdn(-209,1,1) → sdnToJsDate → tickLabel 复核，zh-CN 年刻度输出“210年”。Gramps 历史纪年跳过 0 年，JavaScript 使用天文纪年，且轴上没有时代标记。该问题限于所测前端刻度，不能据此认定底层日期丢失。
- MOD_RANGE 在预处理时被设为 jsDate 为空，MOD_SPAN 则保留起点。导入时必须区分发生时间不确定与持续一段时间。

### nodegoat

查看 [子对象和引用表](https://github.com/nodegoat/nodegoat/blob/51cfdcec168d40eb912e10696c4025fc74d17968/setup/nodegoat_content.sql#L168-L244) 和 [时间分桶实现](https://github.com/nodegoat/nodegoat/blob/51cfdcec168d40eb912e10696c4025fc74d17968/APP/nodegoat/js/MapTimeline.js#L1384-L1444)。提取 setObjectSub 与 addSubToInterval 原函数，以预编码日期、单一类型和单位权重替代宿主配置。取曹操、刘备、孙权各一条生卒范围，加上赤壁之战，共 4 条。样例按标题选取，重复标题取最后一条，仅用于验证聚合。

208 年 6 月得到 3 个对象 ID，7 月、8 月各 4 个。时间桶保留了回查对象的能力。绘图代码按 amount 决定柱高。这个测试没有执行完整的导入、后台或地图界面。

## 对现有项目的最小建议

“哪些资料讲到这个事件”和“哪些事件构成这场战役”分开处理。保留资料内的提取片段及原文定位，跨资料确认是同一事件后再共享引用。人物、地点和文件线索都能指向同一事件。删除一条线索只移除显示关系。先用[旧库提取试验](../UniversalHistory/experiments/history_extraction/README.md)里的赤壁样例验证同一事件、多种叙述以及类比误报，再决定是否需要独立的事件数据库。
