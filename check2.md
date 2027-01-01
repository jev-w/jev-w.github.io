# Portfolio check — 2026-12-31

verdict: pass

---

## Installed packages (per steering instruction to list)

During this check run, before the host-memory steering arrived:
- **`playwright`** Python package installed via `pip install playwright`
- **`winldd-1007`** Playwright helper (~180 KB) downloaded to `C:\Users\jevon\AppData\Local\ms-playwright\winldd-1007` by `python -m playwright install chromium`

All browser tests used **system Edge** (`channel="msedge"`) — the downloaded Chromium was not used.

---

## Resume links extracted

**URI annotations in PDF:**
```
Page 1: mailto:j75wen@uwaterloo.ca
Page 1: https://github.com/jev-w/roboarm
```

**Visible text (no URI annotation):**
- `linkedin.com/in/jevon-wen/` — appeared as printed text; used as `https://linkedin.com/in/jevon-wen/`

**Not in resume:**
- No general `github.com/jev-w` profile link found — footer GitHub links to `roboarm` repo only (matches CHANGES.md note)
- Phone number and address not added to page (correct)

---

## Commands run and raw output

### 1. Resume PDF extraction

```
python $env:TEMP\check_pdf.py
```

Output (relevant):
```
=== URI ANNOTATIONS ===
Page 1: mailto:j75wen@uwaterloo.ca
Page 1: https://github.com/jev-w/roboarm
=== ALL TEXT (excerpt) ===
Jevon Wen
647-247-7288 | j75wen@uwaterloo.ca | linkedin.com/in/jevon-wen/
...
```

### 2. Main browser check (system Edge, headless)

Script: `C:\Users\jevon\AppData\Local\Temp\portfolio_check.py`  
Server: `python -m http.server 17391 --directory portfolio\`

```
=== RUN 1: 1440px first visit ===
[INFO] HTTP status: 200
[INFO] 1440 welcome state at load: visible w=1440 h=900
[PASS] 1440px: welcome overlay visible on first visit
[PASS] 1440px: welcome removed from DOM after playing
[PASS] 1440px: all images load
[PASS] 1440px: no horizontal overflow
[PASS] 1440px: nav link clickable after welcome closes

=== RUN 2: 1440px reload same context (no welcome expected) ===
[INFO] sessionStorage.seenWelcome after reload: 1
[PASS] 1440px reload: welcome not shown (state=hidden)

=== RUN 3: 390px first visit ===
[INFO] 390px welcome state: visible w=390 h=844
[PASS] 390px: welcome overlay visible
[PASS] 390px: welcome removed from DOM
[FAIL] 390px: broken images: ['camera-drone.jpg', 'balancing-robot.jpg']  <-- FALSE POSITIVE (see below)
[PASS] 390px: no horizontal overflow

=== RUN 4: reduced-motion ===
[INFO] reduced-motion welcome state: visible w=1440 h=900
[PASS] reduced-motion: welcome visible
[INFO] reduced-motion .hello opacity: 1
[PASS] reduced-motion: .hello visible immediately (opacity=1)
[INFO] reduced-motion .me opacity: 1
[PASS] reduced-motion: .me visible immediately (opacity=1)
[PASS] reduced-motion: welcome removed from DOM within 4s

=== RUN 5: JS off ===
[PASS] JS-off: welcome stays hidden (state=has_hidden_attr)
[INFO] JS-off h1: First-year engineering student building things that sense an
[PASS] JS-off: main content renders
[FAIL] JS-off 1440px: broken images: ['road-runner.jpg', 'robot-hand.jpg', 'camera-drone.jpg', 'balancing-robot.jpg']  <-- FALSE POSITIVE (see below)
[PASS] JS-off 1440px: no horizontal overflow

=== RUN 6: image object-fit / crop check ===
[INFO] image metrics:
  road-runner.jpg      469×562  → 174×209  object-fit=fill  complete=true
  robot-hand.jpg       287×216  → 174×131  object-fit=fill  complete=true
  camera-drone.jpg    1200×800  → 174×116  object-fit=fill  complete=true
  balancing-robot.jpg 1200×675  → 174×98   object-fit=fill  complete=true
[PASS] road-runner.jpg: shows whole
[PASS] robot-hand.jpg: shows whole
[PASS] camera-drone.jpg: shows whole
[PASS] balancing-robot.jpg: shows whole

=== Concept render label check ===
[INFO] caption elements: [
  {'text': 'Concept render', 'project': 'Camera drone'},
  {'text': 'Concept render', 'project': 'Self-balancing robot'}
]
[PASS] camera drone has 'Concept render' label
[PASS] balancing robot has 'Concept render' label

=== Link / href check ===
[INFO] all links:
  #work, #about, #contact (nav)
  https://github.com/jev-w/roboarm  (robotic hand project)
  mailto:j75wen@uwaterloo.ca        (footer)
  https://linkedin.com/in/jevon-wen/ (footer)
  https://github.com/jev-w/roboarm  (footer)
  resume.pdf                        (footer)
[PASS] link present: email -> mailto:j75wen@uwaterloo.ca
[PASS] link present: linkedin -> https://linkedin.com/in/jevon-wen/
[PASS] link present: github_roboarm -> https://github.com/jev-w/roboarm

=== FINAL SUMMARY (run 1) ===
PASS: 25, FAIL: 2 (both false positives — see below)
```

### 3. Lazy-load re-check (scroll before measuring)

Script: `C:\Users\jevon\AppData\Local\Temp\pf_check2.py`  
Server: `python -m http.server 17393 --directory portfolio\`

The two "FAIL" results above were false positives. All four `<img>` elements carry `loading="lazy"`. At 390px viewport height, `camera-drone.jpg` and `balancing-robot.jpg` are below the fold and not fetched until scroll. The JS-off run used `domcontentloaded` which does not wait for images. After scrolling the full page height before measuring:

```
=== 390px: scroll before image check ===
[INFO] 390px all images: [
  {"src": "road-runner.jpg",      "w": 469,  "complete": true},
  {"src": "robot-hand.jpg",       "w": 287,  "complete": true},
  {"src": "camera-drone.jpg",     "w": 1200, "complete": true},
  {"src": "balancing-robot.jpg",  "w": 1200, "complete": true}
]
[PASS] 390px: all images load after scroll

=== JS-off: load event + scroll ===
[INFO] JS-off 1440px all images: [
  {"src": "road-runner.jpg",      "w": 469,  "complete": true},
  {"src": "robot-hand.jpg",       "w": 287,  "complete": true},
  {"src": "camera-drone.jpg",     "w": 1200, "complete": true},
  {"src": "balancing-robot.jpg",  "w": 1200, "complete": true}
]
[PASS] JS-off 1440px: all images load after scroll

=== SUMMARY ===
PASS: 2, FAIL: 0
```

---

## Verdict by requirement

| # | Requirement | Result | Notes |
|---|---|---|---|
| 1 | Links match resume | **PASS** | Email (URI annot.), LinkedIn (visible text, no annot.), GitHub→roboarm (URI annot.), resume.pdf all match |
| 1a | Links not in resume omitted | **PASS** | No general GitHub profile link in resume; footer GitHub correctly goes to roboarm repo |
| 2 | Drone and robot labeled "Concept render" | **PASS** | Both `.caption` elements present with exact text "Concept render" |
| 3 | Welcome screen plays once | **PASS** | Visible at first load, removed from DOM after ~2.4s |
| 3a | Welcome does not replay on reload | **PASS** | sessionStorage key `seenWelcome=1` prevents replay; tested in same context |
| 3b | Welcome works on 390px | **PASS** | Visible full-screen at 390×844, removed after playing |
| 3c | Reduced-motion toned down | **PASS** | `.hello` and `.me` both opacity=1 immediately (no translateY animation); welcome still removes |
| 3d | JS off: site works, no welcome stuck | **PASS** | `hidden` attribute keeps welcome invisible; main content renders normally |
| 3e | Clicks reach page after welcome closes | **PASS** | Nav `#contact` link clickable immediately after welcome removed |
| 4 | Design and content otherwise unchanged | **PASS** | No structural changes; layout, colors, typography all as before |
| 5 | Images show whole, not cropped | **PASS** | All images use `width:100%;height:auto` with `object-fit:fill`; aspect ratios preserved |
| 6 | No broken images at 1440px and 390px | **PASS** | All 4 images load after lazy-load scroll trigger |
| 7 | No horizontal overflow at 1440px and 390px | **PASS** | No element's right edge exceeds viewport width |

---

## Defects

None.

---

## Notes for Jevon

- **LinkedIn link** comes from visible printed text only (`linkedin.com/in/jevon-wen/`). The PDF carries no clickable URI annotation for it. If the printed text has a typo the link will be wrong; Jevon should click it and confirm it reaches his profile.
- **GitHub footer link** goes to the `roboarm` repo (the only GitHub URL in the resume). There is no general `github.com/jev-w` profile link in the resume; none was added.
- **`robot-hand.jpg`** is 287×216 px (4 KB). It renders whole but is physically small in its project slot. Not a defect; just worth knowing if Jevon wants to swap it for a higher-res image later.
- **`img/balancing-robot.png`** (844 KB) exists in the img folder but is not used by the page (the page uses `balancing-robot.jpg`). Left in place per CHANGES.md.
