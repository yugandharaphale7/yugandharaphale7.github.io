# Yugandhar Aphale — Portfolio

Personal portfolio for Yugandhar Aphale, a Computer Science and Engineering (Data Science) student focused on quantitative finance, machine learning, data engineering and reproducible financial research.

Live site: [yugandharaphale7.github.io](https://yugandharaphale7.github.io/)

## Structure

The portfolio is a lightweight static GitHub Pages site:

- `index.html` contains the complete layout, styling, content and tab behaviour.
- `YugandharAphaleResume.pdf` is the downloadable academic CV.
- `LICENSE` contains the MIT license.

The site keeps three sections:

- **Projects** — quantitative finance, data science, applied AI and analytical systems.
- **Research** — unpublished research projects with limitations stated explicitly.
- **Skills** — languages, machine learning, data and finance capabilities.

Projects are ordered by the latest commit in their associated repository, with the newest work first. The Spirit Airlines model is an independent Excel project and is listed after the repository-backed projects because it has no repository activity date in this site.

There is no build step, framework dependency or local server requirement. The page uses a flat black-and-white palette with system sans-serif and monospace fonts, and has no external font dependency.

## Featured work

The portfolio includes approved public repository links for:

- [DCF Valuation and Scenario Engine](https://github.com/yugandharaphale7/dcf-valuation-module)
- [Institutional Flow Tracker](https://github.com/yugandharaphale7/institutional_flow_tracker)
- [Behavioral Market Reaction Lab](https://github.com/yugandharaphale7/behavioral-market-reaction-lab)
- [NeuralLab](https://github.com/yugandharaphale7/neurallab)
- [ScamLens](https://github.com/yugandharaphale7/scamlens), with a [live demo](https://scamlens-self.vercel.app)
- [PROMETHEUS](https://github.com/yugandharaphale7/PROMETHEUS)

It also describes selected private projects without exposing private repository URLs:

- Hybrid Stock Prediction Model — Phase 1 and Phase 2
- AI-Powered Financial Digital Twin
- DataForge

The portfolio also retains the Spirit Airlines Chapter 11 DIP and waterfall model and the two unpublished research projects.

## Deploy to GitHub Pages

This repository is already configured as the root profile site for `yugandharaphale7`.

For a new deployment or fork:

1. Create a repository named exactly `<username>.github.io`.
2. Put `index.html` and any linked assets in the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main`, and choose `/ (root)`.
5. Save. The site will be available at `https://<username>.github.io/`.

## Updating content

Edit the relevant HTML in `index.html`:

- Header and positioning: `.hero` and the introductory paragraph.
- Contact links: the navigation inside `.bar`.
- Project cards: the `#projects` section.
- Research cards: the `#research` section.
- Skills: the `#skills` section.
- Typography, grayscale palette and responsive behaviour: the CSS variables and media queries near the top of the file.

Public repository links should only be added when the repository is intended for public viewing. Private projects can be described without linking their repository URLs.

## Validation checklist

Before pushing an update:

```bash
# Check that the HTML is present and the resume exists
 test -s index.html && test -s YugandharAphaleResume.pdf

# Check that the public links use the intended repositories
 grep -nE 'github.com/yugandharaphale7|scamlens-self.vercel.app' index.html
```

GitHub Pages serves the site directly from the `main` branch; no package installation is required.
