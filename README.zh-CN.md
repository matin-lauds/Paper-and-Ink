# 编辑式界面设计

**简体中文** · [English](README.en.md)

一套适用于设置页、个人工作区和内容管理页的浅色网页设计规范。示例用衬线标题、窄幅正文、轻量分隔线和留白区分层级，让读者能先找到分区，再看清每项设置的说明和操作。

[示例页面源码](editorial-ui-design/assets/demo.html) · [样式表](editorial-ui-design/assets/editorial.css) · [设计规范](editorial-ui-design/references/design-system.md) · [验收清单](editorial-ui-design/references/acceptance.md)

## 预览 Paper & Ink

```sh
git clone https://github.com/matin-lauds/editorial-ui-design.git
cd editorial-ui-design
```

直接打开 `editorial-ui-design/assets/demo.html`。示例只使用 HTML 与 CSS，无需构建、JavaScript、外部字体或设计服务。页面使用虚构的工作区和原生控件，未接入偏好保存服务。

- 用 Tab 聚焦 **Skip to content**，按 Enter 跳过导航。通过 **Adjust preferences** 定位到设置区域。
- 在 **Reading layout** 中切换选项，再勾选 **Weekly summary**。可观察控件的焦点和对齐方式，选项不会改变真实账户。
- 缩窄窗口，观察侧栏、双列内容和行尾操作如何调整。关闭透明效果后，文字层级和可点击区域应依然清楚。

## 复用一组设置

把 [editorial.css](editorial-ui-design/assets/editorial.css) 放到示例 HTML 同一目录，或按项目路径修改 `href`。将 `.editorial` 加在外层容器上，内部再使用 `ed-` 组件类。

```html
<link rel="stylesheet" href="./editorial.css">
<main class="editorial" lang="zh-CN">
  <section class="ed-card" aria-labelledby="reading">
    <h2 id="reading">阅读偏好</h2>
    <div class="ed-row">
      <label for="spacing">段落间距</label>
      <select class="ed-field" id="spacing">
        <option>舒适</option>
        <option>紧凑</option>
      </select>
    </div>
    <div class="ed-row">
      <label for="weekly">接收每周摘要</label>
      <input id="weekly" type="checkbox">
    </div>
  </section>
</main>
```

相邻的 `.ed-row` 自动添加细分隔线。多组设置可放入 `.ed-stack`，并列内容使用 `.ed-grid`。保存、错误恢复及禁用状态仍由宿主应用管理。

## 设计参数

| 层次 | 默认值与用途 |
| --- | --- |
| 文字 | Times New Roman 搭配中文宋体回退。正文 16 px，主标题 32–40 px，分区标题 20 px。 |
| 色彩 | `--ed-canvas` 为 `#F5F6F8`，`--ed-ink` 为 `#2E3036`，强调色 `#22242A`，次级文字 `#566163`。 |
| 导航与正文 | `.ed-shell` 使用 224 px 导航栏、28 px 栏间距和最大 1060 px 的内容列。 |
| 圆角与间距 | 导航 30 px，卡片 26 px，表单控件 14 px。`--ed-gap` 和 `--ed-padding` 随视口宽度变化。 |
| 背景材质 | 先提供实色底，浏览器支持时再启用半透明背景与模糊。高光与阴影集中在外层，内部用间距和分隔线分组。 |

接入已有品牌时，优先在 `.editorial` 上覆盖 `--ed-` 变量。保留原有控件语义、事件和数据绑定，避免在卡片内重复叠加背景模糊。若替换系统字体，请确认字体许可。

## 适配验收

| 环境 | 检查重点 |
| --- | --- |
| 1440 px | 导航与主栏对齐，正文不会随窗口无限拉宽。 |
| 768 px 与 760 px | 前者仍为双栏框架。宽度 ≤ 760 px 时导航回到文档流，`.ed-grid` 也切为单列。 |
| 390 px、200% 缩放或较长译文 | 标题与控件可换行，键盘焦点清楚，操作区域可见。 |
| 减少透明度、增强对比度、强制颜色 | 检查实色回退、边框和焦点轮廓。对最终内容重新验证可读性、错误提示与禁用状态。 |

## 在编程助手中使用

将仓库内的 [`editorial-ui-design/`](editorial-ui-design/) 整个目录复制到目标项目的 `.agents/skills/`，保留 [`SKILL.md`](editorial-ui-design/SKILL.md)、`assets/` 和 `references/` 的相对位置。如需跨项目使用，可安装到 `~/.agents/skills/`。下面的示例可直接用于 Codex。

> $editorial-ui-design 以现有设置页为基础，保留表单逻辑，按编辑式设计规范重排导航和设置组，在 390、760、768 和 1440 px 下检查长文本与键盘焦点。

## 许可证

[MIT](LICENSE)。
