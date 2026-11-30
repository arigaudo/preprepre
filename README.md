# ETH ESOP pre-proposal (LaTeX)

The layout copies the sample pre-proposal you showed: logo top left, contact details top right in italics, a bold title with *Thesis Pre-proposal* under it, the date on the right, justified Computer Modern text and numbered references.

**The body text is a sample draft, for inspiration only.** ETH requires the pre-proposal to be developed by you, and an ETH professor or scientist will discuss it with you in the interview. Rewrite it in your own words. Then set `\showsamplenotefalse` in `main.tex` to remove the grey footer line.

## Files

| File | What it is |
|---|---|
| `main.tex` | The document. Your details are in the block at the top. |
| `refs.bib` | References (biblatex + biber, numbered in order of first citation). The bottom part holds extra sources for further reading; they only print if you cite them. |
| `main.pdf` | The last build. |

## Build

- **Locally (MiKTeX is installed):** `latexmk -pdf main.tex`
- **Overleaf:** upload the folder, set the compiler to pdfLaTeX. Overleaf runs biber automatically.

## Still to do

- [ ] Fill in your address in the three red lines at the top. The sample shows a postal address and no name; your name is added as the first line, and you can remove it.
- [ ] Logo: the PDF prints a plain-text stand-in. To use the official logo, put `eth_logo.pdf` or `eth_logo.png` in this folder. Note that ETH's logo is meant for ETH's own documents, so the stand-in or no logo is the safer choice for an applicant.
- [ ] **Word count:** about 516 words from *Introduction* to the end of the timetable, plus 19 in the title. The limit is 500 words, excluding references. On Overleaf, use Menu → Word Count.
- [ ] Red notes in the references: the Procter 2014 title, the official CAIC report, Wyttenbach's initials, and your own NTU report's exact title.
- [ ] Also check: the Haegeli 2011 and Stone 2014 page numbers, and the 0.95 detection value in Zhu 2026, which was seen only in a review, not in the paper.
