# Layout choice

This does not change steps 1–2. The opening message in `SKILL.md` is the only upfront visual guidance.

After the screen plan is confirmed, start from `assets/layouts/layout-picker.html`. Replace `BRAND`, then show that HTML in the chat itself. Do not hand the user a file path, do not open a browser, and do not generate a PNG. Do not ask the layout or these visual adjustments with a question widget.

## 1. Fill in their materials

Replace `BRAND` with the logo, colors, photo, and the sign-in copy from the screen plan. Same content in every preview. Only the layout changes between the three cards.

The three screens should look like finished login pages. Put the logo, title, social buttons, and fields on the form. Use the user's picture as the backdrop behind the centered card, or as the side panel for the Left and Right layouts. Do not put a long sentence into that panel.

- If they gave a logo and no colors, take the colors from the logo.
- If they gave no picture, do not draw unrelated circles, blobs, or a generic pattern. Extend the logo: repeat or enlarge its own shapes and use its colors. A bus mark can become a simple route. Put that drawing in `BRAND.artSvg`. If there is no logo either, leave `artSvg` empty so the panel is a flat brand color.
- If the thread has no logo and no picture, ask once for a logo, and for a photo only if they want one on the page. Wait for it before opening the picker.
- Translate the visible text into the user's language: the sign-in copy in `BRAND` and the picker's own labels in `UI`. Keep the JSON keys and `data-value` codes in English.

## 2. The page has two steps, and the chat starts on the first

1. **Pick.** The first thing in the chat is three live previews side by side: Center, Left, Right. Nothing is selected. Do not choose a layout for the user, and do not open on the adjustment screen.
2. **Tune the one they clicked.** Only after that click, the same HTML shows that layout large. They press Roundness (Small / Medium / Large), Density (Loose / Standard / Compact), the font names in `BRAND.fonts`, and Light or dark (Light / Dark) while the preview updates. "Pick another layout" returns to the three cards. Do not add the removed controls back: another layout picker, background, or a separate font questionnaire.

`BRAND.fonts` always starts with `{ name: "System", family: "system-ui, sans-serif" }`. If the user already named a font, add that exact name next. Then add up to three fonts you recommend from the logo, brand name, and the language of the login copy. For a language with a non-Latin script (e.g. Chinese, Japanese, Arabic), a recommended font must be able to draw it; a Latin-only font falls back to the system font and looks unchanged. Chip labels are the real font names, not moods like "Modern" or "Classic". The preview loads every named font except System.

Do not send a question widget between these steps. Both steps are the same HTML, shown in the chat. The file loads on the pick step. Do not change that.

When they press "Use this" or "Done", the page copies this JSON:

```json
{
  "layout": "left",
  "roundness": "medium",
  "density": "standard",
  "font": "Inter",
  "colorScheme": "light"
}
```

`layout` is `center`, `left`, or `right`. `roundness` is `small`, `medium`, or `large`. `density` is `loose`, `standard`, or `compact`. `font` is the font name the user clicked. `colorScheme` is `light` or `dark`. Ask them to paste that JSON back. Record it in `manifest.design`. Later prompts ("make the logo smaller", "use another background") are applied when they ask.
