# Paper & Ink

Use this Agent Skill to design light, editorial interfaces for settings and personal workspaces. Serif headings and fine rules separate sections. Each explanation stays close to its control as the layout narrows.

[Skill instructions](paper-and-ink/SKILL.md) · [Visual reference](#visual-reference) · [Noncommercial license](#license)

## Visual reference

![Paper and Ink workspace with sidebar navigation, reading preferences and a weekly summary control](paper-and-ink/references/preview.png)

Open the [HTML sample](paper-and-ink/assets/demo.html) locally to try the navigation, layout and notification controls.

## Install the skill

From the target project, use the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js 22.20 or newer. Choose your agent when prompted.

```sh
npx skills add matin-lauds/Paper-and-Ink --skill paper-and-ink
```

For a specific agent, append `-a codex` or `-a claude-code`. To install manually, copy the whole [`paper-and-ink/`](paper-and-ink/) folder. Check for `.agents/skills/paper-and-ink/SKILL.md` in Codex or `.claude/skills/paper-and-ink/SKILL.md` in Claude Code. Other [compatible agents](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) may use a different directory. If upgrading from a differently named copy, disable it after verifying the new installation to avoid duplicate matches.

The sample runs independently of your application. If your assistant can read local files but has no skill installer, ask it to read [SKILL.md](paper-and-ink/SKILL.md) and follow the linked references for your task.

## Try it

In Codex, try the following prompt. In Claude Code, start it with `/paper-and-ink` instead.

> $paper-and-ink Apply Paper & Ink to the preferences screen. Keep our save behavior and form bindings. Check long labels, keyboard focus and the layout on either side of 760 px.

Look for a scoped theme, native controls that retain their behavior and a report on desktop and mobile layouts.

## Typography

Set `--ed-font` on `.editorial`. The body is 16px with 1.52 line height, the page title scales from 32px to 40px and card headings are 17px. The font stack is `"Times New Roman", "Skill Tinos", "Noto Serif SC", "Source Han Serif SC", "Songti SC", serif`.

The [local stylesheet](paper-and-ink/assets/fonts/tinos.css) maps the bundled Latin Tinos Regular to 400 and Bold to 600–700. Keep the `fonts/` directory intact. Other families use the fonts available on the device.

## Demo files and guides

[Sample markup](paper-and-ink/assets/demo.html) · [Stylesheet](paper-and-ink/assets/editorial.css) · [Design system](paper-and-ink/references/design-system.md) · [Acceptance checklist](paper-and-ink/references/acceptance.md)

## Preview Paper & Ink

```sh
git clone https://github.com/matin-lauds/Paper-and-Ink.git
cd Paper-and-Ink
```

Open `paper-and-ink/assets/demo.html` directly. The example uses HTML, CSS and local fonts. It requires no build, JavaScript or external service. The workspace is fictional and the controls have no persistence layer.

- Tab to **Skip to content** and press Enter to bypass navigation. Follow **Adjust preferences** to the settings group.
- Change **Reading layout** and toggle **Weekly summary**. Check the compact spacing, focus and active navigation as you follow the section links. These controls have no effect on a real account.
- Narrow the window and observe how navigation, paired cards and trailing actions adapt. With transparency disabled, headings and controls should remain easy to distinguish.

## Reuse a settings group

Copy the [fonts folder](paper-and-ink/assets/fonts/) and place [editorial.css](paper-and-ink/assets/editorial.css) next to the example HTML or adjust the stylesheet path. Put `.editorial` on the outer container and use the `ed-` classes inside it.

```html
<link rel="stylesheet" href="./fonts/tinos.css">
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
| Typography | Card headings are 17px. Section labels use 18px and supporting copy uses 14px. |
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

## GitHub Packages

For projects that use npm, [configure GitHub Packages authentication](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry#authenticating-to-github-packages) with `read:packages`. Add this scope to your project’s `.npmrc` and keep credentials in your user configuration.

~~~ini
@matin-lauds:registry=https://npm.pkg.github.com
~~~

~~~sh
npm install @matin-lauds/paper-and-ink
~~~

To install the skill manually, copy `node_modules/@matin-lauds/paper-and-ink/paper-and-ink/` into your agent’s skills directory. You can also [download a release ZIP](https://github.com/matin-lauds/Paper-and-Ink/releases) without registry credentials.

## License

[Noncommercial License 1.0](LICENSE) · Copyright © 2026 Amireux ([@matin-lauds](https://github.com/matin-lauds)).

You may install, use, adapt and share this version for noncommercial purposes under the license. **Commercial use requires prior written permission.** Contact [@matin-lauds](https://github.com/matin-lauds) with the intended use, distribution and duration. Earlier versions retain their original terms.

The bundled [Tinos](https://fontsource.org/fonts/tinos) files from `@fontsource/tinos` 6.0.2 retain their separate [SIL Open Font License 1.1](paper-and-ink/assets/fonts/OFL.txt).
