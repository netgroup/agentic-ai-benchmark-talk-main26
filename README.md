# A Playground for Benchmarking Agentic AI in Network Management — MAIN 2026 talk

## Live page

**https://netgroup.github.io/agentic-ai-benchmark-talk-main26/**

- Slides, interactive: <https://netgroup.github.io/agentic-ai-benchmark-talk-main26/slides/presentation.html>
- Slides, PDF: <https://netgroup.github.io/agentic-ai-benchmark-talk-main26/slides/presentation.pdf>

Talk materials for the paper presented at **MAIN 2026** (Mediterranean Artificial
Intelligence and Networking), Technical Session 5 "AI for Network Design, Modeling
and Management", 2 July 2026, Mondello (Palermo), Italy.

The talk covers the accepted paper and shows preliminary results from **ANI-Gamut**,
ongoing work submitted to CNSM 2026 (under review). The deck has 18 main slides plus
one backup slide (benign onboarding numbers).

**Authors:** Stefano Salsano, Andrea Mayer, Lorenzo Bracciale, Pierpaolo Loreti,
Giuseppe Bianchi (University of Rome Tor Vergata).

## Contents

```
docs/
  index.html                 landing page (GitHub Pages, served from main / docs)
  slides/
    presentation.html        self-contained Reveal.js deck (offline)
    presentation.pdf         exported PDF (regenerate with the Save as PDF button)
    assets/
      reveal/                Reveal.js 5.1.0, vendored locally (MIT, see LICENSE inside)
      cnsm-architecture.png  HAI / NMAA / ANI architecture figure
```

GitHub Pages is served from branch `main`, folder `/docs`.

## Viewing the slides

Open `docs/slides/presentation.html` in Chrome. It runs offline, no network needed.
Arrow keys or a presenter remote to navigate, `S` for speaker notes, `F` for fullscreen.

## Exporting the PDF

Click **Save as PDF** in the deck. It reloads in print mode and opens the print
dialog. In Chrome pick destination "Save as PDF", enable "Background graphics",
margins None, then save as `docs/slides/presentation.pdf`.

## Branding

The title slide uses a text wordmark for Tor Vergata so the deck works with no
external files. To use the official logo, drop `tor-vergata-logo.png` into
`docs/slides/assets/` and replace the `.tv-wordmark` block in the title slide with
an `<img>`.

## Funding

Italian MUR PRIN 2022 NEWTON, co-funded by PNRR / NextGenerationEU (Italia Domani).

## License

Slides and landing page: CC BY 4.0 (see `LICENSE`). The paper is © IEEE.
Reveal.js is MIT licensed (see `docs/slides/assets/reveal/LICENSE`).
