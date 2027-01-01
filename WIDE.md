# Wide layout changes

Undo: copy `index.before-wide.html` over `index.html`.

## What changed

- **1050px and up:** two columns. Name, nav, headline and intro stay put on the left. Projects and contact are on the right.
- **1280px and up:** pictures sit beside the text in a 16rem column (was 11rem).
- **1700px and up (new):** type and width grow with the screen. Root size is `clamp(20px, 1.17vw, 30px)`, max width is 66rem, picture column is 19rem. At 2560 the content fills about 71%.
- **1050-1279px fix:** removed an empty beige strip beside the pictures.
- **No upscaling:** no picture is drawn larger than its real pixels.
- All words, links, "Concept render" labels and the welcome screen are kept.

## Your 7:22 PM edits

The page changed while this was being built (nav order About, Work, Contact; footer GitHub link to `github.com/jev-w`). The first wide version overwrote both. Both are now put back.

## Small differences from before

- The headline and intro now sit just outside the page's `<main>` tag, so screen readers no longer count them as main content.

- Below 1050px the layout is the same, with one difference: on a phone the finger picture now shows at 287px instead of being stretched to the column.
- From 1050 to 1699px body text stays 19px. Headings, nav and spacing are a bit larger.

## Looks weak

- The finger picture is only 287x216, so it looks small next to the others, most of all at 2560. A larger render would fix it.
- Road Runner is 469px wide, so at 2560 there is a wider gap between it and its text.

## Checked

- Screenshots: 390, 1440, 1920, 2560x1216 (also 1100 and a tall 2560, not saved here).
- Nav links Work, About, Contact and a page refresh, at 1440x900 and 2560x1216. The welcome screen did not replay after refresh.
- "About" scrolls the page only slightly on wide screens, since the intro is already on screen.
