# Editorial UI Design

[简体中文](README.md) · **English**

A light design system for preferences, personal workspaces and content management. Serif headings, a bounded reading column and fine dividers let readers scan sections before reading the description and control for each setting.

[Sample markup](editorial-ui-design/assets/demo.html) · [Stylesheet](editorial-ui-design/assets/editorial.css) · [Design system](editorial-ui-design/references/design-system.md) · [Acceptance checklist](editorial-ui-design/references/acceptance.md)

## Preview Paper & Ink

```sh
git clone https://github.com/matin-lauds/editorial-ui-design.git
cd editorial-ui-design
```

Open `editorial-ui-design/assets/demo.html` directly. The example uses HTML and CSS with system fonts. It requires no build, JavaScript or external service. The workspace is fictional and the controls have no persistence layer.

- Tab to **Skip to content** and press Enter to bypass navigation. Follow **Adjust preferences** to the settings group.
- Change **Reading layout** and toggle **Weekly summary**. Inspect focus and alignment. These controls have no effect on a real account.
- Narrow the window and observe how navigation, paired cards and trailing actions adapt. With transparency disabled, headings and controls should remain easy to distinguish.

## Reuse a settings group

Place [editorial.css](editorial-ui-design/assets/editorial.css) next to the example HTML or adjust the stylesheet path. Put `.editorial` on the outer container and use the `ed-` classes inside it.

```html
<link rel="stylesheet" href="./editorial.css">
<main class="editorial" lang="en">
  <section class="ed-card" aria-labelledby="reading">
    <h2 id="reading">Reading preferences</h2>
    <div class="ed-row">
      <label for="spacing">Paragraph spacing</label>
      <select class="ed-field" id="spacing">
        <option>Comfortable</option>
        <option>Compact</option>
      </select>
    </div>
    <div class="ed-row">
      <label for="weekly">Receive a weekly summary</label>
      <input id="weekly" type="checkbox">
    </div>
  </section>
</main>
```

Adjacent `.ed-row` elements get a fine divider. Use `.ed-stack` for successive groups and `.ed-grid` for paired cards. The application handles saving, recovery from errors and disabled states.

## Design values

| Layer | Default and purpose |
| --- | --- |
| Typography | Times New Roman with Chinese serif fallbacks. Body text is 16 px, page headings 32–40 px and section headings 20 px. |
| Color | `--ed-canvas` is `#F5F6F8`, `--ed-ink` is `#2E3036`, strong text is `#22242A` and secondary text is `#566163`. |
| Navigation and content | `.ed-shell` uses a 224 px navigation column, a 28 px gap and a content column capped at 1060 px. |
| Geometry | Navigation, cards and fields use 30, 26 and 14 px radii respectively. `--ed-gap` and `--ed-padding` adapt to viewport width. |
| Surfaces | Solid backgrounds work by default. Supporting browsers add translucency and blur. Keep highlights on outer surfaces and use spacing and dividers inside. |

Override `--ed-` variables on `.editorial` to match an existing brand. Preserve native semantics, event handlers and data bindings. Avoid stacking blur inside cards and verify font licenses before introducing new typefaces.

## Review at the breakpoint

| Environment | Check |
| --- | --- |
| 1440 px | Navigation and content line up, with a bounded reading width. |
| 768 px and 760 px | At 768 px the shell retains two columns. At 760 px and below navigation enters normal flow and `.ed-grid` stacks. |
| 390 px, 200% zoom or longer translations | Controls wrap without obscuring labels, actions or keyboard focus. |
| Reduced transparency, increased contrast and forced colors | Check opaque backgrounds, borders and focus rings. Recheck readability, errors and disabled states using final content. |

## Use with a coding agent

Copy the inner [`editorial-ui-design/`](editorial-ui-design/) directory, including [`SKILL.md`](editorial-ui-design/SKILL.md), `assets/` and `references/`, into the target project’s `.agents/skills/`. For user-wide installation, use `~/.agents/skills/`. Try this request in Codex.

> $editorial-ui-design Preserve our existing form behavior. Adapt navigation and settings groups to this design, then check long labels and keyboard focus at 390, 760, 768 and 1440 px.

## License

[MIT](LICENSE).
