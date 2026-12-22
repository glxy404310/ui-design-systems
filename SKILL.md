---
name: ui-design-systems
description: "为新建或重新设计的网页、应用、仪表盘和 UI 组件提供六套设计规范，由用户选择后应用。支持 Apple HIG、Google Material Design 3、Microsoft Fluent 2、IBM Carbon、Atlassian Design 和 Ant Design。也可用于按名称查阅、比较规范与官方文档。"
---

# UI 设计规范六选一

## 先判断是否需要选风格

- **只查资料或比较规范**时直接回答，附上相关官方链接。比较或提及某个系统不代表用户已选它。
- **用户已经指定**名称、明确简称或菜单编号时，直接采用。用户明确改选时，以最近一次选择为准。
- **继续同一个设计**时，沿用对话或项目中已确认的风格。局部微调保留现有设计。独立新任务重新判断，不把上次选择当作跨项目默认值。
- **新设计或全面改版，尚未选定**时，用下面的菜单提问一次，等用户回复再设计、生成预览或改文件。没有明确答复时不默认选第一项，也不按产品类型自动决定。

## 选择菜单

向用户展示下表的前三列，保留编号顺序。用用户的语言询问「这次想用哪套设计规范？回复编号或名称即可。」如果选择控件放不下六项，直接在对话中列全。

| 编号 | 设计系统 | 适用场景与可见差异 | 按需读取 | 官方入口 |
| --- | --- | --- | --- | --- |
| 1 | Apple HIG | Apple 平台应用、设置页。原生导航、分组列表、动态字号 | [Apple](references/apple-hig.md) | [人机界面指南](https://developer.apple.com/design/human-interface-guidelines/) |
| 2 | Google Material Design 3 | 多设备应用。按窗口切换单栏与双栏，用色彩区分操作和容器 | [Material](references/material-3.md) | [栅格与间距](https://m3.material.io/m3/pages/grids-spacing) |
| 3 | Microsoft Fluent 2 | 办公工具、编辑器。紧凑的命令栏、4px 间距基准、浮层分级 | [Fluent](references/fluent-2.md) | [布局](https://fluent2.microsoft.design/layout) |
| 4 | IBM Carbon | 数据表、分析工具。列对齐、分层灰底、行选择与批量操作 | [Carbon](references/carbon.md) | [间距](https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview) |
| 5 | Atlassian Design | 看板、团队协作。状态和选中态清晰，统一用命名变量管理间距 | [Atlassian](references/atlassian.md) | [间距](https://atlassian.design/foundations/spacing/) |
| 6 | Ant Design | 中文中后台、表单和查询页。24 栅格布局，筛选区与表格对齐 | [Ant Design](references/ant-design.md) | [布局](https://ant.design/docs/spec/layout-cn/) |

用户回复「②」「2」「M3」均指第 2 项。仅在菜单语境下解释数字，保留原始任务和其他要求。若用户在两套之间犹豫，结合当前任务说明具体差异，请用户定夺。仅当用户明确委托代选时才直接推荐并采用一套。

## 按选择执行

1. 从本文件所在目录打开选中项的参考页。仅在用户要求比较或组合时读取多套。将所选体系和当前任务联系起来，接着完成原请求，不再要求确认。
2. 对照现有组件、主题变量、平台和用户指定的参考图。保留明确的品牌与功能要求。将规范落实到布局、间距、文字层级、色彩和交互状态。采用某套视觉风格本身不要求更换前端框架或安装组件库。
3. 只处理请求的范围。纯咨询直接给建议，做界面时按实际目标检查窄屏、长文本、键盘焦点和关键状态，并完成对应参考页的检查。不要把菜单、规范说明或来源链接插进产品界面。
4. 交付时简述采用的体系、关键决定和相关官方原文链接。区分官方规则、示例与项目取舍。涉及最新版、精确参数或实现差异时先核对对应官方页面。不能访问时说明限制，使用参考页的备选来源或标明依据为本地摘要。
