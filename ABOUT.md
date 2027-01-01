# About section

## Final text

> I'm studying Mechanical Engineering on the co-op stream at Waterloo. Outside class I'm on the Formula Electric team and won first at the Magna robotics competition last fall.

## Resume source for each claim

| Claim | Source in resume |
|-------|-----------------|
| Mechanical Engineering, co-op stream, Waterloo | Education: "Bachelor of Applied Science in Mechanical Engineering, Co-op" |
| Formula Electric team | Experience: "Tractive & Driveline Team Member — Waterloo Formula Electric" |
| Won first at the Magna robotics competition | Projects: "Won 1st among 20+ teams in the Magna International Robotics and Fault Prediction Competition" |

## What changed in index.html

- `id="about"` removed from the `.hero` div (the sticky left-column intro).
- New `<section id="about">` added in `.right-col`, after `</main>` and before the contact `<footer>`.
  Styled with the existing `.label` class ("About") and default `section` padding; a `border-top` rule (`#about{border-top:1px solid var(--line)}`) added to CSS to visually separate it from the work section.
- No other markup or styles changed.
- Backup saved as `index.before-about.html`.

## Verified at

| Viewport | Result |
|----------|--------|
| 2560×1216 | About section scrolled into view, nav link highlighted |
| 1440×900  | About section scrolled into view, nav link highlighted |
| 390px phone | About section scrolled into view, layout correct |
