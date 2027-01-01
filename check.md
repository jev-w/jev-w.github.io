verdict: pass

# Check of portfolio/index.html

Checked against Jevon's ask: minimalistic, clean, effortless personal portfolio,
with a font and vibe that do NOT look AI-generated, in the manner of neuropage.io.
Rendered at 1440px (desktop) and 390px (phone, via `<iframe width="390">` wrapper
because headless Edge will not go narrower than ~500px). All claims about Jevon
verified against memory, not only NOTES.md.

## Commands run

### 1. Scratch folder + phone iframe wrapper (wrapper written beside index.html so `src="index.html"` resolves)
```
New-Item -ItemType Directory -Force -Path C:\Users\jevon\.kiro\crew\workspace\portfolio\_check_scratch
# _phone_wrap.html: <iframe src="index.html" width="390" height="1600">
```

### 2. Desktop render at 1440px
```
& msedge.exe --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1 `
  --window-size=1440,2200 --screenshot="_check_scratch\desktop_1440.png" `
  file:///C:/Users/jevon/.kiro/crew/workspace/portfolio/index.html
```
Raw output (stderr is benign Edge noise; file wrote):
```
[ERROR ...named_mojo... ] Failed to claim pipe name ...; another process may already own it: Access is denied. (0x5)
[ERROR ...fcfd_client_helper.cc] Failed to retrieve access token
202814 bytes written to file ...\desktop_1440.png
```

### 3. Phone render at 390px (through iframe wrapper)
```
& msedge.exe --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1 `
  --window-size=430,1650 --screenshot="_check_scratch\phone_390.png" `
  file:///C:/Users/jevon/.kiro/crew/workspace/portfolio/_phone_wrap.html
```
Raw output:
```
109389 bytes written to file ...\phone_390.png
```

### 4. Heading tags and alt / aria-label in source
```
Select-String index.html -Pattern '<h[1-6]'
```
Raw output:
```
<h1
<h3
<h3
<h3
<h3
<h2
```
```
Select-String index.html -Pattern 'aria-label|alt='
```
Raw output:
```
<nav aria-label="Primary">
<div class="shot" role="img" aria-label="Photo slot for Road Runner">Photo slot</div>
<div class="shot" role="img" aria-label="Photo slot for robot finger module">Photo slot</div>
<div class="shot" role="img" aria-label="Photo slot for camera drone">Photo slot</div>
<div class="shot" role="img" aria-label="Photo slot for self-balancing robot">Photo slot</div>
```

### 5. Fraunces font fetch (confirm the font actually loads, not a Georgia fallback)
```
GET https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,340;9..144,420;9..144,560&display=swap
```
Raw output (trimmed): valid CSS, four @font-face blocks (weights 300/400/500/600),
each with a real .ttf at fonts.gstatic.com, e.g.
```
@font-face { font-family:'Fraunces'; font-weight:400; src:url(.../fraunces/v40/...gg7S2nfgRYIctxujDg.ttf) format('truetype'); }
```

### 6. Fact check against memory (memory_recall)
Query: Road Runner ME100, IR 95.8%/24 trials, 12V DC motor, finger, drone, balancing robot, Waterloo.
Raw matches returned:
- `project.road_runner.type`: "ME100 University of Waterloo 6-person group project: Road Runner, a two-player tabletop conveyor obstacle toy with a 12V DC motor-driven belt, IR stop sensor..."
- `project.road_runner.key_metrics`: "IR stop validated at 95.8% reliability over 24 trials ... 12V DC motor..."
- `project.balancing_robot.hardware`: "2x TT DC gear motors ... MPU-6050 IMU ... Arduino Uno" (two-wheel balancing robot confirmed).
- Finger module and camera drone confirmed from history (tendon-driven finger CAD; carbon-frame camera drone CAD+FEA).

## Findings

Layout / overflow
- 1440px: nothing clips or overflows. Single centred ~44rem column, large vertical
  gaps, four project rows with hairline dividers (not identical bordered cards),
  footer contact. Clean and roomy.
- 390px: nothing clips or overflows. Column reflows to one stack; project photo
  slot drops below its text (`.proj` becomes single-column, `.shot-col` order:2).
  Text wraps, no horizontal scroll, right edge is the grey iframe backdrop only.

Font
- Fraunces loads from Google Fonts and renders (distinctive serif in both shots:
  the "g", "y", "f" are the Fraunces face, not Georgia). Font URL serves valid
  @font-face + .ttf. One font carries the whole page, as asked. Falls back to
  Georgia/serif offline, still readable.

Contrast
- Ink #201c19 on paper #f6f3ee is near-black on warm off-white: very high contrast.
- Muted brown-grey #6f655b on the same paper is used for secondary text only;
  reads fine at the sizes used.
- Accent clay #b5543a on paper reads clearly for links and the two accent words.

Links / nav
- Nav anchors (#work, #about, #contact) point at real in-page ids; About -> hero
  (id=about), Work -> section, Contact -> footer. All resolve.
- Email (mailto:you@example.com), LinkedIn, Resume (resume.pdf) are the KNOWN
  placeholders called out in NOTES.md and in an HTML comment. Not a defect.

Headings / alt
- One h1 (hero). Project titles are h3, contact is h2. The h2 sits AFTER the h3s
  in source order, so the outline is h1 -> h3(x4) -> h2. Minor: the contact h2
  would read more correctly as a section heading placed before its content level,
  and the projects jump h1 -> h3 (no h2 for "Selected work", which is a styled
  <p class="label">). Not a clip/vibe defect; cosmetic a11y nit only.
- Photo slots use role="img" with descriptive aria-label each. Sane.

Vibe (does it look AI-made?)
- No. Characterful serif display, one accent, text-led rows instead of a grid of
  identical rounded cards, honest empty photo slots instead of stock images,
  no gradients/glass/emoji/pill-badges. Reads hand-made, in the neuropage spirit.

Truth of claims
- All project claims match memory. Road Runner wording (6-person ME100, 12V DC
  belt, IR stop 95.8%/24 trials, SolidWorks/3D printing/hand calcs/sensor
  integration) is accurate. No padded skills (no GD&T/firmware). "First-year
  engineering, University of Waterloo" with no specific major stated: correct,
  memory confirms no major is known.

## Unfinished, honestly
- Email, LinkedIn, resume.pdf are placeholders Jevon must fill (resume.pdf does
  not exist, so that link 404s until added). Flagged in the page comment and NOTES.
- Every project photo is an empty "Photo slot"; no real images exist yet.
These are expected per the brief's "known placeholders" and do not fail the check.

## Screenshots
- Desktop 1440px: C:\Users\jevon\.kiro\crew\workspace\portfolio\_check_scratch\desktop_1440.png
- Phone 390px:   C:\Users\jevon\.kiro\crew\workspace\portfolio\_check_scratch\phone_390.png
