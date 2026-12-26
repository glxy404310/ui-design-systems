# UI 设计规范六选一

`$ui-design-systems` 是一个中文 Codex Skill。设计网页、应用或仪表盘时，你可以先看六套设计规范的区别，再选一套应用到布局、间距、字体、配色和交互状态。也可以直接点名风格，或只查某条规范的官方出处。

## 同一页，六种风格

下面是「纸间印社」的订单查询页。六张示意图使用相同的窗口尺寸和五笔模拟订单，方便对比导航、筛选和表格布局。**点击图片看大图**，在 Codex 里回复对应编号或名称即可选用。

<table>
  <tr>
    <th width="50%" align="left">1 · Apple HIG</th>
    <th width="50%" align="left">2 · Google Material Design 3</th>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><a href="assets/previews/apple-hig.webp"><img src="assets/previews/apple-hig.webp" alt="Apple HIG 订单查询页，浅色侧栏、分段控件和分组列表" width="100%"></a></p>
      在侧栏切换页面，用分段控件查看不同状态的订单。
    </td>
    <td width="50%" valign="top">
      <p><a href="assets/previews/material-3.webp"><img src="assets/previews/material-3.webp" alt="Google Material Design 3 订单查询页，紫色导航栏与并排的订单列表和详情" width="100%"></a></p>
      左侧选订单，右侧查看商品与发货详情。
    </td>
  </tr>
  <tr>
    <th width="50%" align="left">3 · Microsoft Fluent 2</th>
    <th width="50%" align="left">4 · IBM Carbon</th>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><a href="assets/previews/fluent-2.webp"><img src="assets/previews/fluent-2.webp" alt="Microsoft Fluent 2 订单查询页，蓝色顶栏、横向命令栏和带头像的订单列表" width="100%"></a></p>
      把新建、导出和刷新放在列表上方的命令栏。
    </td>
    <td width="50%" valign="top">
      <p><a href="assets/previews/carbon.webp"><img src="assets/previews/carbon.webp" alt="IBM Carbon 订单查询页，黑色顶栏、直角工具栏和灰底数据表" width="100%"></a></p>
      搜索和筛选紧贴表头，方便逐行核对金额与状态。
    </td>
  </tr>
  <tr>
    <th width="50%" align="left">5 · Atlassian Design</th>
    <th width="50%" align="left">6 · Ant Design</th>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><a href="assets/previews/atlassian.webp"><img src="assets/previews/atlassian.webp" alt="Atlassian Design 订单查询页，工作空间侧栏、视图页签与带下拉箭头的状态标签" width="100%"></a></p>
      用页签切换列表和看板，用彩色标签区分订单状态。
    </td>
    <td width="50%" valign="top">
      <p><a href="assets/previews/ant-design.webp"><img src="assets/previews/ant-design.webp" alt="Ant Design 订单查询页，深色侧栏、分栏查询表单、订单表格和分页" width="100%"></a></p>
      用 24 栅格对齐多项查询条件，结果和分页独立显示。
    </td>
  </tr>
</table>

## 一次对话怎么用

安装后，在 Codex 里输入下面的请求。

```text
$ui-design-systems 帮我设计一个订单查询页，包含订单号、客户、状态筛选和结果表格。先给布局方案。
```

Codex 会列出六个选项，编号与预览图一致。回复 `6`，就会按 Ant Design 继续处理刚才的订单页。宽屏下三个筛选项可以各占 8 格，窄屏下每项占满 24 格。继续说「再加一个日期筛选」即可沿用这次选择。

### 中文指南与官方文档

| 编号 | 设计系统与中文指南 | 适合解决的问题 | 官方文档 |
| --- | --- | --- | --- |
| 1 | [Apple HIG](references/apple-hig.md) | 设置页如何适应安全区、分屏和动态字号？ | [人机界面指南](https://developer.apple.com/design/human-interface-guidelines/) |
| 2 | [Google Material Design 3](references/material-3.md) | 收件箱怎样在单栏与双栏间切换，并保留阅读位置？ | [栅格与间距](https://m3.material.io/m3/pages/grids-spacing) |
| 3 | [Microsoft Fluent 2](references/fluent-2.md) | 编辑器如何按 4px 基准安排图标、文字和命令组？ | [布局](https://fluent2.microsoft.design/layout) |
| 4 | [IBM Carbon](references/carbon.md) | 数据表怎样兼顾密度、列对齐和批量操作？ | [间距标尺](https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview) |
| 5 | [Atlassian Design](references/atlassian.md) | 团队看板如何统一间距变量，区分任务状态和选中态？ | [间距变量](https://atlassian.design/foundations/spacing/) |
| 6 | [Ant Design](references/ant-design.md) | 后台表单如何用 24 栅格对齐筛选区和查询结果？ | [布局](https://ant.design/docs/spec/layout-cn/) |

## 安装

下面两种方式任选其一。如果已经装过同名技能，可以直接使用，避免重复安装。

### 方式一 · 让 Codex 安装

把这段话发给 Codex。仓库根目录就包含 [SKILL.md](SKILL.md)，所以安装路径填 `.`。

```text
$skill-installer 请从 GitHub 仓库 glxy404310/ui-design-systems 的 main 分支安装技能。使用仓库根目录（--path .），技能名指定为 ui-design-systems（--name ui-design-systems）。
```

### 方式二 · 手动安装

在 PowerShell、macOS 或 Linux 终端运行以下命令，将技能安装到个人目录，供不同项目共用。

```shell
git clone https://github.com/glxy404310/ui-design-systems.git "$HOME/.agents/skills/ui-design-systems"
```

只在当前项目使用时，可以把目标目录改为项目根目录下的 `.agents/skills/ui-design-systems`。没有 Git 也可以[下载 ZIP](https://github.com/glxy404310/ui-design-systems/archive/refs/heads/main.zip)，解压后将包含 `SKILL.md` 的那一层目录改名为 `ui-design-systems`，放到相同位置。请保留 `agents/` 和 `references/` 两个子目录。

### 确认安装

在 Codex CLI 或 IDE 扩展中输入 `$` 或运行 `/skills`，查看是否能选到 `ui-design-systems`。在 ChatGPT 桌面端使用技能时，可输入 `@` 选择技能，再输入示例中的任务描述。如果未显示，先确认 `SKILL.md` 直接位于 `ui-design-systems/` 下，再重启客户端。更多说明见 [Codex 技能文档](https://developers.openai.com/codex/skills/)。

## 更多用法

**直接指定风格**　已经明确选哪套时，Codex 会跳过菜单。

```text
$ui-design-systems 用 Material 3 设计邮件列表。给出手机单栏、平板双栏两种布局，说明切换时怎样保留当前邮件。
```

**在已有项目中修改**　可以限定改动范围，保留现有技术栈和品牌配色。

```text
$ui-design-systems 按 Fluent 2 调整编辑器的命令栏间距和键盘焦点。保留现有组件库和主题色，只改命令栏。
```

**只查资料或比较规范**　直接获得对照和官方链接，不会要求先选风格。

```text
$ui-design-systems 对比 Carbon 和 Atlassian 如何表示 8px、16px、24px 间距，列出变量名和官方来源。
```

同一个设计会沿用已确认的选择，也可以随时点名切换。开始独立的新设计时，如果没有指定风格，Codex 会重新询问。六份中文指南分别列出规范要点、应用示例和检查方法，示例中的页面布局可根据项目需求调整。

<details>
<summary>预览图说明与图标来源</summary>

预览图是根据各套规范制作的静态示例，店铺、版画与订单均为虚构。实际页面会随项目内容、品牌和窗口大小调整。

界面图标来自 [Lucide](https://lucide.dev/license)、[Material Symbols](https://github.com/google/material-design-icons)、[Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons)、[Carbon Icons](https://github.com/carbon-design-system/carbon/tree/main/packages/icons) 和 [Ant Design Icons](https://github.com/ant-design/ant-design-icons)。

</details>
