# Portfolio build notes

## Sites I actually looked at (screenshots in `refs/`)
- **neuropage.io** (`refs/neuropage.png`) — the site Jevon linked.
- **brittanychiang.com** (`refs/bchiang.png`) — hand-made minimal dev portfolio.
- Tried rauno.me and bartoszjarocki.com too; both refused the headless browser, so I did not use them.

## What I borrowed (ideas only, no copying)
- **Type**: neuropage leads with a big *serif* display headline, not a sans. That is the main "not AI" move — AI defaults reach for system-ui / Inter. So I picked a characterful serif (**Fraunces**) and let one font carry the whole page, as Jevon asked.
- **Spacing**: both sites use a lot of empty room around a narrow column of text. I used a single centred ~720px column with large vertical gaps between sections.
- **Layout**: from brittanychiang — name + role sit together at the top like a masthead, then prose, then work, then contact. Text-led, not a grid of cards. Projects are plain rows with a divider line, not identical bordered pill-cards (the look Jevon rejected).
- **Accent**: both use exactly one accent colour. I used one warm clay/terracotta (#b5543a), not neuropage's violet, so nothing is copied. Links and the few marks use only that.

## Deliberately avoided (Jevon's "AI-generated" list + the brief)
- system-ui font, gradients, glassmorphism, emoji, pill badges, stock slogans.
- No "I design and build things that move." / coloured full stop.
- No row of identical rounded bordered cards.

## Font delivery
- Fraunces is loaded from Google Fonts via a `<link>` tag (a CDN, no npm install, no local build). Needs internet to render the characterful face; without it the page falls back to Georgia/serif and still reads fine.

## Content — true facts only
- Name: Jevon.
- Status: first-year engineering student, University of Waterloo. (Memory confirms "first-year engineering" + "University of Waterloo"; no specific major/program is confirmed, so none is stated.)
- Road Runner (finished): ME100, 6-person team, two-player tabletop conveyor obstacle toy, 12V DC motor belt drive. Jevon's own parts: obstacle randomization, obstacle design, IR-sensor stop validated 95.8% over 24 trials. Tools: SolidWorks, 3D printing, hand calculations, sensor integration. (Did NOT do GD&T/tolerancing/firmware — not claimed.)
- Shown as "in progress": robot finger module, camera drone, self-balancing robot. Listed as current experiments only, no finished claims.

## Placeholders (NOT real — must be filled by Jevon)
- Email: `you@example.com` (mailto link)
- LinkedIn: `https://www.linkedin.com/in/your-handle` 
- Resume: `resume.pdf` (file does not exist yet)
- Photo slots: no real project photos / no face photos existed in `C:\Users\jevon\.kiro\crew`. Each project row has a labelled empty image slot (`figure.shot`) that says "photo slot" until a real image is dropped in.
