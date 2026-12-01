# Layout choice

This does not change steps 1–2. The opening message in `SKILL.md` is the only upfront visual guidance.

After the screen plan is confirmed, start from `assets/layouts/layout-picker.html`. Replace `BRAND`, then show that HTML in the chat itself. Do not hand the user a file path, do not open a browser, and do not generate a PNG. Do not ask the layout or these visual adjustments with a question widget.

## 1. Fill in their materials

Replace `BRAND` with the logo, colors, photo, and the sign-in copy from the screen plan. Same content in every preview. Only the layout changes between the three cards.

The three screens should look like finished login pages. Put the logo, title, social buttons, and fields on the form. Use the user's picture as the backdrop behind the centered card, or as the side panel for 置左 and 置右. Do not put a long sentence into that panel.

- If they gave a logo and no colors, take the colors from the logo.
- If they gave no picture, do not draw unrelated circles, blobs, or a generic pattern. Extend the logo: repeat or enlarge its own shapes and use its colors. A bus mark can become a simple route. Put that drawing in `BRAND.artSvg`. If there is no logo either, leave `artSvg` empty so the panel is a flat brand color.
- If the thread has no logo and no picture, ask once for a logo, and for a photo only if they want one on the page. Wait for it before opening the picker.
- Translate the visible labels when the user is not writing Chinese. Keep the JSON keys in English.

## 2. The page has two steps, and the chat starts on the first

1. **Pick.** The first thing in the chat is three live previews side by side: 置中, 置左, 置右. Nothing is selected. Do not choose a layout for the user, and do not open on the adjustment screen.
2. **Tune the one they clicked.** Only after that click, the same HTML shows that layout large. They press 圓角（小／中／大）, 疏密（寬鬆／標準／緊湊）, the font names in `BRAND.fonts`, and 明暗（淺色／深色） while the preview updates. 換一個方向 returns to the three cards. Do not add the removed controls back: another layout picker, background, or a separate font questionnaire.

`BRAND.fonts` always starts with `{ name: "系統字體", family: "system-ui, sans-serif" }`. If the user already named a font, add that exact name next. Then add up to three fonts you recommend from the logo, brand name, and the language of the login copy. For Traditional Chinese, a recommended font must be able to draw Chinese; a Latin-only font falls back to the system font and looks unchanged. Chip labels are the real names, not 現代／經典／圓潤. The preview loads every named font except 系統字體.

Do not send a question widget between these steps. Both steps are the same HTML, shown in the chat. The file loads on the pick step. Do not change that.

When they press 就用這個 or 完成微調, the page copies this JSON:

```json
{
  "layout": "left",
  "roundness": "medium",
  "density": "standard",
  "font": "Noto Sans TC",
  "colorScheme": "light"
}
```

`layout` is `center`, `left`, or `right`. `roundness` is `small`, `medium`, or `large`. `density` is `loose`, `standard`, or `compact`. `font` is the font name the user clicked. `colorScheme` is `light` or `dark`. Ask them to paste that JSON back. Record it in `manifest.design`. Later prompts ("Logo 小一點", "背景換一張") are applied when they ask.
