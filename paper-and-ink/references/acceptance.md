# Acceptance checklist

- Render desktop 1440px, tablet 768px, narrow mobile 390px and 320px. No horizontal overflow or blocked navigation. Test 200% zoom and long localized labels.
- Confirm heading hierarchy, alignment, consistent white rims, radius ladder, subtle shadows and clear text. On light material, check actual composited text against its backgrounds; aim for at least 4.5:1 normal text and 3:1 large text and relevant UI boundaries.
- Test keyboard-only traversal, visible focus ring, native input associations, active navigation announcements, readable error messages and disabled actions. Buttons represent actions, links represent navigation. Verify touch targets around 44px.
- Check no-filter fallback, reduced transparency, forced colors and any existing reduced-motion implementation. Don't introduce another theme or animation library.
- Verify the regular and bold Skill Tinos files load locally when Times New Roman is unavailable. Test mixed English and Chinese text with available device fonts. Keep the included font license with the files. Exclude real account identifiers, secrets, copied logos and proprietary font files.
- In the demo, use Adjust preferences, switch Reading layout to Compact and check that spacing contracts in browsers with `:has()`. Tab to the checkboxes and toggle them with Space. Confirm the knob position and fill change and the native checkbox is visible in forced colors.
- Confirm the target app's functionality and layout remain intact. Sample page demonstrates structure only, not a production interaction suite or a verified accessibility certificate.
