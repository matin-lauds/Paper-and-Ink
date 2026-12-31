# Visual system

## Typography and tokens

- Background: porcelain silver `#F5F6F8`, never muddy gray or saturated wallpaper.
- Ink: normal `#2E3036`, strong `#22242A`, tertiary `#566163`. Use solid tertiary for readable metadata rather than fading all text. Reserve red for genuine destructive or error states and pair with language.
- Set `--ed-font` to `"Times New Roman", "Skill Tinos", "Noto Serif SC", "Source Han Serif SC", "Songti SC", serif`. Use the same family for the shell, select fields and buttons. The browser uses locally available glyphs. The bundled Latin subset of Tinos supplies weight 400 and a bold face for 600–700. Chinese text relies on installed serif fonts.
- Load [fonts/tinos.css](../assets/fonts/tinos.css) before [editorial.css](../assets/editorial.css). When adapting the example, keep the local font files and [OFL license](../assets/fonts/OFL.txt) beside the font stylesheet so its relative URLs resolve.
- Body 16px / 1.52. Page title 32–40px / 1.16 / weight 700 / −0.015em. Use 18px for the settings section title, 17px bold for row titles and 14px for secondary text. Give icon-only actions accessible names.
- Radius ladder: 10 / 14 / 20 / 26 / 30 / 999px. Use 26px on standalone cards and 30px on navigation chrome. Use 14px internal controls and capsule buttons.
- Gap `clamp(14px, 1.2vw, 18px)`, panel inset `clamp(18px, 1.55vw, 24px)`. The compact example reduces gaps to 12px, insets to 16px and vertical row padding from 14px to 8px.

## Material and depth

Use 38% white on cards, 78% on the navigation surface and 60% on buttons. Apply 28px card blur and 32px navigation blur with saturation near 185–190%. White top and bottom inset edges, a thin charcoal perimeter and a diffuse 0 10px 30px shadow define the surface. Prefer solid white for reduced transparency or unsupported backdrop filters. On mobile use 14px blur and 116% saturation. Keep internal separators light and avoid stacking blur layers.

Use dark ink on translucent white pill buttons with a minimum height of 44px. Emphasize the main action with weight 600. A 48 × 28px switch uses a native checkbox inside a 44px high label. Indicate state through knob position as well as color. In forced colors restore the native checkbox. Reserve chevrons for actual navigation.

## Layout

- Desktop: sticky 224px side navigation with 20px viewport insets, 30px radius and its own overflow. Inner padding around 24px × 14px. Use 18px outline icons with 1.65px strokes, a quiet gray selected background and bold dark text.
- Main workspace starts about 272px from desktop left and uses up to 1060px actual content; page heading margin 32–46px top and common page gap below. Align cards and headers on same grid. Dashboard two equal columns; settings groups commonly one wide card or paired cards.
- Use grouped rows with aligned titles, metadata and controls. A group container has one material treatment, low-contrast internal separators, content-driven row heights, enough room for translated text.
- At 1080px and below, narrow the rail to 176px and reduce four detail tiles to two columns. At 960px stack paired settings. At 760px and below use a compact top navigation and a single content column. Let translated labels wrap.
- Dialogs: use target app's existing modality, translucent material where readable, solid fallback, clear heading and action order. Preserve focus management and dismissal semantics.

The in-page anchors move focus. Browsers supporting `:has()` highlight the current fragment and preview the selected reading density. For app navigation, bind `aria-current="page"` to the active route and remove the attribute from inactive links. For section links, use `aria-current="location"` only when the current location is tracked.
