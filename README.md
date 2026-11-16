# The Promise, Perils, and Responsible Use of LLMs and AI Agents in Science

Companion site for the WNPRC Bright Minds Seminar of 17 November 2026.
Aleks Stanic, MD, PhD · Department of Obstetrics and Gynecology, University of Wisconsin–Madison

**Open the site: [alexs42.github.io/BrightMinds-Resources](https://alexs42.github.io/BrightMinds-Resources/)**. It reads well on a phone.

## What is here

| Page | What it is |
|---|---|
| [Follow the slides](https://alexs42.github.io/BrightMinds-Resources/presentation.html) | All 46 slides as a web page, with the three animations. Any figure can be enlarged. |
| [Read the resources](https://alexs42.github.io/BrightMinds-Resources/read.html) | The five rules, the Red Line for research data, the models and coding agents current in November 2026, and where to learn more. |
| [Check the citations](https://alexs42.github.io/BrightMinds-Resources/citations.html) | Every source behind the slides, in slide order, each with a link to the paper or the page. |
| [Open the worked example](https://alexs42.github.io/MRSi-Resources/explainer.html) | The output of the agent run shown on slides 24 and 25, hosted with the July 2026 talk. It is unreviewed agent output, shown as a demonstration of method, and it is not medical advice. |

## The five rules

A large language model (LLM) is a program that predicts the next fragment of text. An AI agent is such a model allowed to act by calling tools in a loop.

1. **Understand LLMs.** A next-token predictor with frozen weights. Fluency is not evidence, confident answers are still merely a guess.
2. **Engineer the context.** Model knows only what has been provided. Give it the goal, the sources and the constraints, and keep the rest out.
3. **Keep agents simple and constrained.** Use the simplest architecture that works, the least privilege that suffices, and version control throughout.
4. **Build verification in.** Sources for every claim, executable evidence for every result, an independent check, and then your own.
5. **Keep the Red Line, and keep your skills.** Sensitive data stays in approved tools, AI use is disclosed, core skills are practiced without the model, and the scientist who signs is the one responsible.

The Red Line is the rule that non-public data may enter only tools approved for that class of data. The
[resources page](https://alexs42.github.io/BrightMinds-Resources/read.html#redline) gives the table for UW–Madison.

## Dates

The talk describes a field that changes monthly. Model names, product names and links were checked on 16 November 2026, and the
model landscape on slide 15 is a snapshot taken on 15 November 2026.

## How the pages are organized

| Path | Contents |
|---|---|
| `index.html` | The home page: four links |
| `presentation.html` | The slides. Titles and text are ordinary web text; each figure is the slide's own picture. |
| `read.html` | The resources page |
| `citations.html` | The citations page |
| `slides/` | The slide figures (lossless WebP, 3200 × 1800 pixels) and the still frames of the three videos |
| `media/` | The three videos (MP4, no sound): word embeddings, the transformer, and the worked example |
| `thumbs/`, `img/`, `fonts/` | Thumbnails for the list of all slides, logos, and the two typefaces |

The site makes no request to any other server: fonts, pictures and videos are all served from this repository.

## Licences

The text, the slide figures and the three videos are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see `LICENSE-CONTENT`). The page code is licensed under the MIT
licence (see `LICENSE`). University marks, the laboratory's emblem and other third-party material are not covered by
either licence; see `NOTICE.md`.
