# What every app shares

The full rules are in ARTO-Desktop's [UI and UX guidelines](https://github.com/HolagundiWorks/ARTO-Desktop/blob/main/docs/design/ui-ux-guidelines.md),
and the values in [tokens.json](https://github.com/HolagundiWorks/ARTO-Desktop/blob/main/assets/design-tokens/tokens.json). Change them there, not here.

- Light only, Carbon White. No dark theme.
- Noto Sans. Sizes 11 caption, 13 body, 14 title, 18 headline, 24 display.
- Spacing 4, 8, 12, 16, 24. Icons 16. Buttons 28 high.
- One filled blue button on a page. Colour never carries a meaning alone.
- The same task has the same steps, order, names and icons in every app.

| Colour | Value |
| --- | --- |
| Background | #FFFFFF |
| Layer | #F4F4F4 |
| Text, secondary text | #161616, #525252 |
| Border, strong border | #C6C6C6, #8D8D8D |
| Action, link, focus | #0F62FE |
| Error | #DA1E28 |

## The Windows shell

1. A menu across the top.
2. Side panes that float over the workspace. They are strips of icons that open under the pointer; there are no buttons
   to fold them.
3. A workspace in a frame with rounded corners.
4. A command box below it in ARTO and ARTO Draft (Ctrl+K). ARTO Sheets has none.

## The phone shell

A top bar with the logo, then the way back, title and page actions. ARTO opens its main places from a side panel; COBIT
has them on a floating bar at the foot. Saved details open read-only until Edit.

## Where the apps differ today

- ARTO and COBIT use WinUI's NavigationView for the side panel; ARTO Draft and ARTO Sheets use their own floating pane.
- ARTO, ARTO Draft and ARTO Sheets each carry WinUI styles; only ARTO and COBIT are checked against the tokens by
  `scripts/Test-DesignTokens.ps1`.
- The phone design standards of ARTO and COBIT are separate files and have drifted apart, for example in the menu.
