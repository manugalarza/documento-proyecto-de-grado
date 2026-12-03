# Automatic Detection of Illegal Mining in the Colombian Amazon from FLIR Videos: Noise Cleaning, Leakage-Free Partitioning and Panoptic Segmentation

**Universidad de los Andes**\
School of Engineering\
Department of Systems and Computing Engineering\
Undergraduate Degree Project

This repository maintains the group manuscript for an undergraduate research project on detecting evidence of illegal mining in forward-looking infrared (FLIR) video of the Colombian Amazon. The project studies how sensor noise, on-screen flight symbology and visual dependence between frames affect analysis and evaluation. It also investigates how panoptic segmentation can represent mining-related objects and surrounding regions in the same image.

## Authors and supervision

| Author | Contribution |
| --- | --- |
| Laura Fernanda Martínez Galindo | HUD removal and noise cleaning |
| Manuela Galarza Velasco | Panoptic segmentation |
| Jorge Eduardo Solórzano Díaz | Visual clustering and group-based dataset partitioning |

**Adviser** — Juan Pablo Reyes Gómez, PhD\
**Co-adviser** — Mario Linares-Vásquez, PhD

The [institutional cover](secciones/00_portada.tex) records the project title, authors and academic supervision.

## Research components

- **HUD removal and noise cleaning.** The preprocessing component removes the head-up display (HUD), characterises noise across sensor regimes and applies self-supervised denoising.
- **Panoptic segmentation.** The segmentation component identifies countable objects and contextual regions to help interpret evidence of mining activity in FLIR imagery.
- **Visual clustering and dataset partitioning.** The partitioning component audits cross-split dependence, uses DINOv2 and CLIP visual representations and density-based clustering, and assigns whole groups to splits using mixed-integer linear programming. The manuscript reports descriptive YOLO11m evaluation of the resulting partitioning policies.

The manuscript reports component-level evaluations and partial integration checks. End-to-end validation remains pending. The partitioning results quantify specific forms of visual dependence. Temporal independence remains unverified.

## Repository layout

```text
.
├── main.tex                  # Manuscript entry point
├── preamble.tex              # Packages, commands and bibliography configuration
├── local.bib                 # Manuscript bibliography
├── secciones/                # Cover, shared sections and appendix
│   ├── cleaning/             # Laura's design, results and discussion
│   ├── partitioning/         # Jorge's design, results and discussion
│   └── panoptic/             # Manuela's design, results and discussion
├── figures/                  # Manuscript graphics and legacy examples
├── tables/                   # External result tables and legacy examples
├── equations/                # Legacy standalone equation example
└── acronyms.tex              # Legacy acronym definitions
```

The active build starts at [main.tex](main.tex), loads [preamble.tex](preamble.tex) and [local.bib](local.bib), and follows the inputs under [secciones/](secciones/). The partitioning results import [the F06 validation table](tables/jorge_f06.tex) and [the common-test table](tables/jorge_oe4_test.tex). The standalone template files `keeping-up.tex`, `biblio.tex`, `code.tex`, `figures.tex`, `language.tex`, `math.tex` and `tables.tex` are outside the active build, as are `acronyms.tex` and [the sample equation](equations/bellman.tex). The manuscript defines its active equations in the relevant sections.

## Build the manuscript

### Local build

Use **Tectonic 0.17.0** for the validated local build. It uses an XeTeX-based LaTeX engine and a TeX Live-derived package bundle. The project uses **BibTeX** through BibLaTeX. Required packages include `biblatex` with the IEEE style, `hyperref`, `fancyref`, `graphicx`, TikZ/PGF, `booktabs`, `amsmath` and the New TX text and math fonts. Full package declarations are in [preamble.tex](preamble.tex) and [main.tex](main.tex). [Tectonic documentation](https://tectonic-typesetting.github.io/book/latest/)

With `tectonic` on your PATH, run these commands from the repository root in a Bash shell (Git Bash on Windows).

```bash
mkdir -p build
tectonic --keep-logs --outdir build main.tex
```

Tectonic resolves packages through its bundle and handles the bibliography and LaTeX passes. The PDF is written to `build/main.pdf`. Keep the PDF and build outputs outside commits.

### Overleaf

Upload the authorised project files with `main.tex` at the project root. In **Settings → Compiler**, select **XeLaTeX** and set **Main document** to `main.tex`. BibLaTeX selects BibTeX through `backend=bibtex`. Hosted compilation remains pending verification. [Overleaf compiler settings](https://docs.overleaf.com/getting-started/recompiling-your-project/selecting-a-tex-live-version-and-latex-compiler) · [Main document](https://docs.overleaf.com/getting-started/recompiling-your-project/the-main-document)

## Editorial conventions

- Use British English and write in a clear, direct and descriptive academic style.
- Add bibliography entries to [local.bib](local.bib). Use a non-breaking space before a citation, as in `method~\cite{key}`. For the template's abbreviations, use `\ie`, `\eg` and `\cf` where appropriate.
- Use unnumbered section, subsection and subsubsection headings. The settings in [main.tex](main.tex) preserve the contents and PDF navigation. Use `\fref{sec:...}`, `\Fref{sec:...}` or `\nameref{sec:...}` for linked section titles.
- Give new figures and tables descriptive captions and unique labels with `fig:` and `tab:` prefixes. Put `\label` after `\caption` and use `\fref` or `\ref` for the cross-reference. Use `\eqref` for numbered equations and `eq:` labels. Keep image paths relative and put reusable table sources in [tables/](tables/).
- For inline numbered lists, use `enumerate*` with `label=(\arabic*)`. The preamble provides a `python` listing environment and `\spy` for inline Python snippets.
- Keep component-specific edits in their modules and coordinate changes to shared sections. Use `\pendiente{...}` for manuscript items that must stay visible and `\authorcomment[note]{Author}{Comment}` for draft-only annotations.

## Related implementations

The research implementations are maintained separately from the manuscript.

| Component | Public code |
| --- | --- |
| HUD removal and denoising | [HUD removal script](https://github.com/Laura-Martinez-Galindo/proyecto-FAC/blob/main/scripts/limpiar_hud.py) and [denoising source](https://github.com/Laura-Martinez-Galindo/proyecto-FAC/tree/main/scripts/fac_denoise) |
| Panoptic segmentation | [Panoptic segmentation source](https://github.com/manugalarza/proyecto-segementacion-panoptica/tree/main/src/panoptic_mining) |
| Visual clustering and partitioning | [FLIR Leakage-Aware Clustering Pipeline](https://github.com/Kazzu00/flir-leakage-pipeline) |

## Data and confidentiality

The Colombian Aerospace Force (FAC) supplied the aerial FLIR video for authorised academic use. Access to original recordings, extracted frames, annotations and restricted derivatives is governed by the project’s data-handling conditions. The researcher confirmed permission to include the selected illustrations in the group manuscript. Open distribution of the compiled PDF, source archive or restricted visual material requires separate documented clearance.
