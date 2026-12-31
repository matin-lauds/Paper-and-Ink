---
name: paper-and-ink
description: Design or refine bright editorial web application interfaces, settings, dashboards, forms, and navigation using classical serif typography, porcelain-silver backgrounds, glass cards, crisp rims, restrained ink and responsive, accessible controls. Use when implementing or reviewing a coherent light visual system without changing application behavior.
license: Noncommercial use only. See LICENSE for terms and commercial permissions.
---

# Paper & Ink

## Workflow

1. Inspect existing screens, markup, design tokens, reusable components, fonts and breakpoints. Preserve the target application's own brand, content, logic and interaction patterns. Do not introduce a second theme or redesign unrelated screens.
2. Read [references/design-system.md](references/design-system.md) and map colors, typography, spacing, surfaces, navigation and controls to the target app's existing tokens. Prefer adapting existing primitives to duplicating them.
3. For a settings workspace, start with a full-height translucent side rail, an aligned title, a compact profile row, paired settings and small detail cards. Keep labels and helper text together. Put outlined icons at the leading edge and pill controls or switches at the trailing edge. Use one blur layer per stack, white rims and diffuse shadows. Preserve existing navigation when styling just one component.
4. Use semantic navigation, headings, labels, buttons, status text and actual actionable elements. Keep logical reading order. Include meaningful visual focus, sufficient text contrast, enlarged touch targets, solid fallback and user preference handling. Do not disable selection, zoom or keyboard access to mimic a visual reference.
5. Resolve [editorial.css](assets/editorial.css) and [the sample](assets/demo.html) relative to this file. Apply `.editorial` to the workspace and use its `ed-` classes inside. For one embedded component, omit the full-page background and minimum height. Load [the local font stylesheet](assets/fonts/tinos.css) before the design CSS and keep its sibling font files and license together. Use Times New Roman first, then Skill Tinos and the [CJK serif fallbacks](references/design-system.md#typography-and-tokens).
6. Render the target app at narrow mobile, tablet and desktop widths; exercise key interactions and audit [references/acceptance.md](references/acceptance.md). Report what was changed and tested, and any unverified accessibility or compatibility concerns.

## Boundaries

Preserve the existing motion system when present. This skill specifies visual appearance, not custom refraction shaders or an animation engine. Do not copy real account content or credentials into examples. Never promise compliance or production visual validation if only static source was inspected.

For UI work, compare the rendered result with the [visual reference](references/preview.png). Keep the [font files and notices](assets/fonts/) together if reusing the sample styles.
