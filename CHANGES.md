# Portfolio changes — 2026-12-31

## Links updated

| Location | Old value | New value | Source |
|---|---|---|---|
| Footer — Email | placeholder | `mailto:j75wen@uwaterloo.ca` | PDF URI annotation |
| Footer — LinkedIn | placeholder | `https://linkedin.com/in/jevon-wen/` | Visible text in PDF (no URI annotation) |
| Footer — GitHub | (none) | `https://github.com/jev-w/roboarm` | PDF URI annotation on Robotic Hand project |
| Footer — Resume | placeholder | `resume.pdf` | File copied from PDF |
| Robotic Hand project | (no link) | `https://github.com/jev-w/roboarm` | PDF URI annotation |

**Note on LinkedIn:** `linkedin.com/in/jevon-wen/` appeared as printed visible text in the resume but carried no clickable URI annotation. It was used as written (a full, unambiguous URL).

**Not added:** no general GitHub profile link was found in the resume — the only GitHub URL in the PDF points to the `roboarm` repository.

Phone number and street address were not added to the page.

## Images placed

| Project | File | Source |
|---|---|---|
| Road Runner | `img/road-runner.jpg` | Photo attached by Jevon (real finished build — no label) |
| Robotic Hand | `img/robot-hand.jpg` | CAD render attached by Jevon |
| Camera Drone | `img/camera-drone.jpg` | CAD render attached by Jevon |
| Self-Balancing Robot | `img/balancing-robot.jpg` | Render attached by Jevon; built from upload via `_check_scratch/balrobot.py` |

Images resized/compressed into `portfolio/img/`. Each image displays whole (`object-fit: contain`) on a soft matching background.

## "Concept render" labels

Added to: **Camera Drone** and **Self-Balancing Robot**.  
Not added to: Road Runner (real photo) or Robotic Hand (not requested).

## Welcome animation

Added a full-screen intro overlay shown once per visit (uses `sessionStorage`).  
"Hello" fades in, then "I'm Jevon" appears below it; the overlay then fades out into the site.  
Background matches the site's warm off-white (`#f2ede8`).  
Reduced-motion: animation is instant (no fade, 150 ms total) for users with `prefers-reduced-motion: reduce`.  
JS-off fallback: overlay carries the `hidden` attribute and is revealed only by JS, so the site shows normally without JS.

## Resume PDF

`resume.pdf` copied to `portfolio/resume.pdf`. The Resume link in the footer points to it.

## Unknown file

`img/balancing-robot.png` (844 KB) appeared in the img folder at 17:46 on 2026-12-31. It was not placed in the page (the page uses `balancing-robot.jpg`). It was left in place.

## Deleted

`portfolio/_check_scratch/` — temporary checker files from an earlier session.

## What could not be confirmed

- **LinkedIn annotation:** LinkedIn URL came from visible text only. If the printed text has a typo, the link will be wrong.
- **GitHub profile link:** No general `github.com/jev-w` profile link was found in the resume. The footer GitHub link goes to the `roboarm` repo specifically.
- **Robotic Hand image:** The source image was only 287×216 px (small). It displays whole but will appear physically small in its project slot.
