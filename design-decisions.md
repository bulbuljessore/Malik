# Design decisions — shahidalparvezmalik.com (landing page concept, 2026-11-27)

**Site type:** personal portfolio, senior IT infrastructure manager. **Visitor:** EU recruiter / hiring manager. **One action:** make contact.
**Source of truth:** the live site. No facts, numbers or logos added.

## References and the ONE technique taken from each
| Reference (library) | Technique |
|---|---|
| Shift5 (`shift5-io`) | One solid color panel for the headline, plus a numbered mono status list |
| Overland AI (`overland-ai`) | Telemetry strip under the hero (here: site, role, since, relocation) |
| Commonwealth Fusion (`cfs-energy`) | Asymmetric numbered photo grid with small mono labels |
| Dishoom (`dishoom-com`, cross-industry) | Real archive photos with specific captions that tell the story |

## Decisions
- **Look comes from:** fibre work on a live site. Single-mode fibre jacket yellow is the accent.
- **Color:** field `#E9ECEA` (cool grey, not cream) · ink `#0E1A20` · yellow `#F4C20D`.
- **Type:** Archivo (wide, heavy for display; normal width for body) + IBM Plex Mono for labels.
- **Signature moment:** one yellow fibre line runs through the career from Kyiv to Rooppur, lights up as you scroll, and ends in an open port labelled Europe.
- **Motion budget:** the fibre line only. Everything else is still.
- **Banned:** the AI cloud/data-centre hero image on the current site (hard fail H4), keyword pill rows, 3x2 icon cards, two-button template hero, cookie-card look.

## Self-score (00-QUALITY-STANDARD, self-assessed from screenshots at 1440, 390, 360)
Hard fails: none found. S1:2 S2:2 S3:2 S4:2 S5:1 S6:2 S7:1 S8:1 S9:1 S10:2 = **16/20 (LIBRARY level)**.
Weakest: imagery (phone photos, uneven light, many selfies), signature moment (the fibre line is quiet), craft detail.
Not tested: speed, screen reader, real phone.

## New copy that needs the client's approval
"Keeping critical IT running." · "Hands on the cable. Responsible for the service." · "What I look after" · "On site at Rooppur." · "One line, from Kyiv to Rooppur." · "Need someone who keeps IT running?" · shortened job and service descriptions.

## Elementor build map
| Section | Elementor | Level |
|---|---|---|
| Header | Theme Builder header, sticky | easy |
| Hero | 2 containers 58/42, yellow background + image container | easy |
| Info strip | 4 containers in a row (2x2 on phone) | easy |
| Profile | Containers + Image; offset with widths | medium |
| Services table | HTML widget, or repeated 3-column containers | easy |
| Photo grid | Containers with different widths and top margins | medium |
| Fibre career line | Containers + Custom Code (the CSS and ~15 lines of JS) | custom code |
| Projects, letters | Container links with hover background | easy |
| Contact | Heading with mailto link | easy |
Global colors: ink #0E1A20, field #E9ECEA, yellow #F4C20D. Global fonts: Archivo, IBM Plex Mono (check width-axis support; upload the variable font if the Google Fonts list lacks it).

## Version 2 (current index.html): corporate, built from the logo
Version 1 is kept as `index-v1.html`. Where this section differs from the notes above, this section wins.
- **Color (sampled from the monogram, rounded):** navy `#001E45` · blue `#003A75` (hover) · steel `#55585E` · silver `#9DAABC` · mist `#F1F3F6` · white. The yellow is removed.
- **Type:** Newsreader (headlines, serif to sit with the monogram) + Archivo (text). The monospace is removed.
- **Logo files:** `assets/logo-color.png` (transparent, light backgrounds), `assets/logo-reversed.png` (white and silver, navy backgrounds), `assets/favicon.png`. Made from the 1000 px webp; ask the client for the vector original before production.
- **Hero:** studio portrait instead of the site selfie; the cooling-towers photo moved to the profile section.
- **New copy to approve:** "Dependable IT for mission-critical projects." · "Hands-on with the infrastructure. Accountable for the service."
- **Trade-off:** calmer and more corporate than v1, with a quieter signature moment. Estimated 15/20 (S1:2 S2:2 S3:1 S4:2 S5:2 S6:2 S7:1 S8:1 S9:1 S10:1).
- **Elementor global colors / fonts:** the values in this section.
