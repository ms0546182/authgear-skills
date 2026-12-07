# Layout picker

After the screen plan is confirmed (SKILL.md step 2), the user picks a layout and fine-tunes it in
`assets/layouts/layout-picker.html`. The result goes in `manifest.design`.

## 1. Fill in their materials

Copy the picker and replace `BRAND` with the user's logo, colours, photo, and the sign-in copy from the screen plan. Every
preview shows the same content; only the layout differs. They should look like finished sign-in pages: logo, title,
social buttons and fields on the form, and the user's picture behind the centred card or in the side panel. Don't put a
long sentence in that panel.

- A logo and no colours: take the colours from the logo.
- No picture: don't draw unrelated circles, blobs or patterns. Extend the logo instead, repeating or enlarging its own
  shapes in its colours (a bus mark can become a simple route), and put that drawing in `BRAND.artSvg`. No logo either:
  leave `artSvg` empty, so the panel is a flat brand colour.
- No logo and no picture in the conversation: ask once for a logo, and for a photo only if they want one on the page.
  Wait for it before showing the picker.
- Translate the visible text into the user's language: the sign-in copy in `BRAND` and the picker's labels in `UI`.
  Keep the JSON keys and `data-value` codes in English.

`BRAND.fonts` always starts with `{ name: "System", family: "system-ui, sans-serif" }`. If the user named a font, add
it next. Then add up to three fonts that suit the logo, the brand name and the language of the sign-in copy. For a
non-Latin script (e.g. Chinese, Japanese, Arabic), a font must be able to draw it, or it falls back to the system font
and looks unchanged. Label the chips with the real font names, not moods like "Modern".

## 2. Show it

- If the client can render HTML in the conversation (e.g. an artifact or canvas), show it there.
- Otherwise write the filled-in copy to a temporary file outside the project, open it in the user's browser (e.g.
  `open` on macOS), and give them the path.

The picker is the question: don't also ask the layout or the adjustments with AskUserQuestion. It opens on three
previews (Center, Left, Right) with nothing selected; don't choose for the user. Clicking one shows it large with the
adjustments: roundness, density, font, and light or dark.

## 3. Read the result

When the user presses "Use this" or "Done", the page copies this JSON and shows it on screen:

```json
{
  "layout": "left",
  "roundness": "medium",
  "density": "standard",
  "font": "Inter",
  "colorScheme": "light"
}
```

`layout` is `center`, `left` or `right`. `roundness` is `small`, `medium` or `large`. `density` is `loose`, `standard`
or `compact`. `font` is the font name they clicked. `colorScheme` is `light` or `dark`. Ask them to paste it back, and
record it in `manifest.design`. Apply later visual requests ("make the logo smaller") when they ask.
