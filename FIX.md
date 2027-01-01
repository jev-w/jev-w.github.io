# Fix: white screen on portfolio refresh

## The bug

`#welcome{display:flex}` overrides the browser's default `[hidden]{display:none}`.
On a refresh `sessionStorage.seenWelcome` is already set, so the script returns early
and never removes the `hidden` attribute. The welcome div stays in the DOM with
`display:flex` (the CSS wins) but its text at `opacity:0` — the whole viewport is
a blank off-white panel covering the page.

Same with JavaScript off: the script never runs, `hidden` stays on the element, but
the CSS flex rule still wins and the layer blocks the page.

## The fix

One line added immediately after the `#welcome{…}` block in `index.html`:

```css
#welcome[hidden]{display:none}
```

The `[hidden]` attribute selector has higher specificity than the bare `#welcome` id
selector, so this rule wins when the attribute is present. When JS removes `hidden`
(first visit) the flex layout takes over as before.

## Test results (Edge 159 headless, CDP)

| Case | computed display | elementFromPoint | Result |
|------|-----------------|-----------------|--------|
| 1. First load — file:// | `flex` | `#welcome` | ✅ welcome plays |
| 2. Refresh — file:// | `none` | `P` (page content) | ✅ page visible |
| 3. JS off — file:// | `none` | `P` (page content) | ✅ page visible |
| 4. First load — 127.0.0.1 | `flex` | `#welcome` | ✅ welcome plays |
| 5. Refresh — 127.0.0.1 | `none` | `P` (page content) | ✅ page visible |

Screenshots are in `C:\Users\jevon\.kiro\crew\scratch\a68c065e\` (01–05 .png).

## What was not changed

Everything else in `index.html` is unchanged — the welcome animation sequence,
sessionStorage logic, reduced-motion path, layout, fonts, and colours.
