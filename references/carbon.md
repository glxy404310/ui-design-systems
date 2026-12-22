# 4 · IBM Carbon

适合分析工具、运营控制台和需要快速比较大量记录的界面。先确定字段顺序、列对齐和常用动作，再选择行高与间距。优先保证同类值可以逐行比较。

## 组件与布局间距

Carbon 为每个间距档位分配一个变量，可用于组件内部留白和组件之间的间隔。下表为官方标尺对应的 px 值，前十档到 64px，完整标尺到 160px。

| 变量 | px | 变量 | px |
| --- | ---: | --- | ---: |
| `$spacing-01` | 2 | `$spacing-08` | 40 |
| `$spacing-02` | 4 | `$spacing-09` | 48 |
| `$spacing-03` | 8 | `$spacing-10` | 64 |
| `$spacing-04` | 12 | `$spacing-11` | 80 |
| `$spacing-05` | 16 | `$spacing-12` | 96 |
| `$spacing-06` | 24 | `$spacing-13` | 160 |
| `$spacing-07` | 32 | | |

需要等距排列时，用父容器的 Stack 或 gap 统一控制，避免相邻组件各设外边距导致留白叠加。小间距适合紧密关联的信息，放大间距时先看哪些内容应当分组。

## 字体、色彩与数据表

- IBM Plex 是 Carbon 的字体家族。高密度工具优先采用 Productive 字阶，内容展示页可按需使用 Expressive 字阶。缺字时为中文选可读且字重相近的后备字体。
- 按主题层级使用背景、边框和状态变量。浅色主题的嵌套层可在白色与 Gray 10 之间交替，深色主题随层级逐步变亮。避免为每个数据块单独添加阴影。
- 表格工具栏承载搜索、筛选和主要操作。行内动作只影响该行，选中多行后显示批量操作和选中数量。根据行内容选择合适的工具栏和行高组合。

## 应用示例 · 服务器清单

固定主机名、状态、负载和更新时间的顺序。数值右对齐，在表头标出单位。把诊断细节放进展开行。选中两台主机后，显示「已选 2 台」与适用的批量动作。

**检查**　筛选和翻页后确认批量操作范围仍清楚。验证长主机名、缺失值和排序状态不会破坏列对齐。

## 官方文档

[间距标尺](https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview) · [字体](https://www.carbondesignsystem.com/building-blocks/foundations/typography/overview) · [颜色与分层](https://www.carbondesignsystem.com/building-blocks/foundations/color/overview) · [数据表](https://www.carbondesignsystem.com/building-blocks/core/components/data-table/guidelines)
