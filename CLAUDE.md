# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A LaTeX lecture-notes project (`book` class) for **MATH-314, Representation Theory of
Finite Groups**, taught by Aluna Rizzoli at the Ecole Polytechnique Federale de
Lausanne in **Spring 2024**, scribed by Sidharth Hariharan. Derived from
[Lecture-Notes-Template-2026][tpl]. There is no code, no tests, and no linter — the
deliverable is `main.pdf`.

**The course is over**, and it is the oldest of the sibling repositories. Two things
follow from that and are worth knowing before you touch anything:

- **These notes carry no `\sorry` markers at all** — the only sibling of which that is
  true. Nothing is flagged as unfinished, so `/fill-sorries` has nothing to do and
  `/check-correctness` is the skill with something to say.
- **This repository had no CI until recently.** The PDF was only ever built on
  whatever machine had TeX Live. See [Publishing](#publishing) for what still needs
  doing in the repository settings.

## Building

`latexmk`, `pdflatex`, `biber`, and `make4ht` are all available locally.

```bash
# Full build with bibliography, output into TeX_Outputs/ (matches .vscode config)
latexmk -pdf -outdir=TeX_Outputs main.tex
```

Compile **at least twice**: `cleveref` and the ToC depend on the `.aux` files, and
citations need a `biber` pass in between. `latexmk` works that out for itself, which
is why CI uses it.

`TeX_Outputs/main.pdf` is **committed** (a general `*.pdf` ignore is deliberately
commented out in `.gitignore`); CI republishes it as `public/LastLocallyCompiled.pdf`.
Keep it refreshed when making substantive content changes.

## Structure

`main.tex` here predates the metadata-macro convention: the course details are written
directly into `\title`, `\author` and `\date`. Leave that alone unless asked.

```
Chapters/1_Intro/     An Introduction to the Theory of Representations of Groups
  1_1_Imp_Defs.tex      Important Definitions
  1_2_Constructions.tex Invariant Constructions
  1_3_Algebras.tex      Group Algebras and Modules
Chapters/2_Char/      Character Theory
  2_1_Ortho_Chars.tex   The Theory of Irreducible Characters  (508 lines)
  2_2_Char_Tables.tex   Character Tables
  2_3_Int.tex           Integrality
Chapters/3_App/       Applications to the Study of Groups
  3_1_First_Examples.tex   Important Classes of Finite Groups
  3_2_Burnside.tex         Burnside's Theorem
  3_3_Products.tex         Products, Products, Products
  3_4_Subgroups.tex        The Character Theory of Subgroups
  3_5_Symmetric_Groups.tex Characters of Symmetric Groups
```

**No template scaffolding, and no `Appendices/` directory** — the only sibling without
one. There is also a `Versions_After_Lectures/` directory, which archives the document
as it stood after each lecture; it is not `\input` by `main.tex`. Treat it as history,
not as content to edit or integrate.

`main.tex` prints **no "latest version" URL**, unlike its siblings. Once Pages is live
the notes will publish to
`https://thefundamentaltheor3m.github.io/RepTheoryEPFL/main.pdf`, and adding that line
would match the others — worth doing, but it is a content change and needs the
author's go-ahead.

`ORGANIZATION.md` cites this repository's *The Theory of Irreducible Characters* as a
worked example of a section with a destination its subsections walk towards.

## Authoring conventions

Every theorem-like environment has a plain form and a boxed `box*` form; **prefer the
boxed form in the notes** — that is what the existing content uses.

- Orange box: `boxtheorem`, `boxproposition`, `boxlemma`, `boxcorollary`
- Cyan box: `boxdefinition`
- Magenta box: `boxconvention`, `boxnotation`, `boxlnotation` (local notation), `boxabbrev`
- Green/red box: `boxexample`, `boxnexample` (non-example), `boxcexample` (counterexample)
- Gray/red box: `boxexercise`, `boxproblem`, `boxwarning`

Numbering: `theorem` and everything sharing its counter number per *section*;
`remark`, `solution`, `convention`, `notation`, `warning`, `abbreviation` are unnumbered.
Cross-reference with `cleveref` — **always `\Cref`, never `\cref`** — and label as
`Ch<N>:<Kind>:<Name>`, with chapters as `Ch<N>:CH`.

Two reference files under `.claude/` carry the conventions, and the skills point at
them rather than restating them:

- **`.claude/STYLE.md`** — how a passage *reads*: the prose voice, the LaTeX
  mechanics, the label scheme and the macro naming conventions. It names four sibling
  repositories as the corpus to imitate, and **this repository is one of them**, so
  its own settled chapters are the nearest corpus there is.
- **`.claude/ORGANIZATION.md`** — where a passage *lives*: the generality ladder that
  decides what earns a chapter, a section and a subsection, plus the naming
  conventions and the format and ownership of `TOPICS.md`.

## The skills

`.claude/skills/`, shared with [Lecture-Notes-Template-2026][tpl] and the sibling
notes repositories. Seven of them:

| Skill | Acts on | Latitude |
| --- | --- | --- |
| `/post-lecture` | one lecture, end to end | composition; owns scope and order only |
| `/address-comments` | `% [CLAUDE]` directives | do exactly what the directive says |
| `/fill-sorries` | `\sorry` markers | work out the mathematics; decide and report |
| `/check-correctness` | what is already written | fix what is false; every change adjudicated |
| `/integrate` | one lecture's raw notes | place new material; never restructure |
| `/organize` | the notes as they stand | rearrange only; add and delete nothing |
| `/americanise` | British spellings | spelling only; never the mathematics |

**This course is over, so two of the seven have nothing to do here.**
`/post-lecture` is the after-lecture pipeline — fill, address, check, respell,
integrate, on one branch and one pull request — and `/integrate` is its last phase.
Both need a lecture to process. They also read from a reusable inbox
(`todays_lecture.tex`) that the template ships and this repository deliberately does
not have; if the author resumes writing up material, copy it from the template first.

The other five all apply to settled notes.

**Two skills do mathematics, under opposite constraints.** `/fill-sorries` supplies an
argument that does not exist, so it has the freest hand in the repository.
`/check-correctness` overwrites one that does, so it changes as little as it can, puts
*every* candidate correction to an independent agent before applying it, and — if it
changed anything — has the result reviewed by two further independent agents on the
pull request. It is the only skill whose subject is whether what is written is *true*.

`\sorry` is the red marker for an unfilled gap, and **there are none here** — nothing
in these notes is flagged as unfinished. That makes `/fill-sorries` inapplicable and
`/check-correctness` the skill of the two that has work to do: the mathematics has
never been independently checked.

`% [CLAUDE]` is the other inline marker — a small, specific writing job the author
delegated during a lecture. There are none here at present. Do not treat one as
ordinary commented-out content, and do not delete one without addressing it.

Three markers record where the notes are no longer purely the lecturer's, and a skill
writes all of them:

| Marker | Written by | Means |
| --- | --- | --- |
| `% [FILLED]` | `/fill-sorries` | an argument supplied that the lecture did not give |
| `% [CORRECTED]` | `/check-correctness` | a statement changed, original quoted for revert-by-eye |
| `% [SUSPECT]` | `/check-correctness` | believed wrong, left unchanged, awaiting the author |

Never write a `% [CLAUDE]` marker: that is the author's channel, and one written by a
skill is work the next run will silently do.

**There is no `TOPICS.md` here yet.** It is the running map of topic to
chapter/section, `/organize` owns it, and `/organize` creates it on its first run
following the format in `ORGANIZATION.md`. It was left uncreated rather than written
from the outside, because every line in it has to be traceable to a lecture and this
course's lecture dates are not recoverable from the repository.

New macros go in `TeX_Setup/shortcuts.tex`, never inline. Representation-theoretic additions go under the `% REPRESENTATION THEORY: GENERAL NOTATION` banner at the end of the file, following the naming conventions in `STYLE.md`.

## Publishing

`.github/workflows/publish-latex.yml` runs on every push/PR to `main`. It is a
**caller**: the build itself is a reusable workflow published by
[Lecture-Notes-Template-2026][tpl] and shared with the sibling notes repositories, so
a fix to the build reaches all of them rather than having to be applied seven times.
**To change how the notes are built, change the template.**

[tpl]: https://github.com/thefundamentaltheor3m/Lecture-Notes-Template-2026

The build compiles `main.pdf` with `latexmk` (so `biber` runs and the bibliography
resolves) and uploads it as an artifact; where that PDF then goes depends on the
trigger:

- **push to `main`** — published to the `gh-pages` root, so
  `https://thefundamentaltheor3m.github.io/RepTheoryEPFL/main.pdf` updates, and
  attached to the `Current` release. The committed `TeX_Outputs/main.pdf` is
  republished alongside it as `LastLocallyCompiled.pdf`.
- **pull request** — published to `preview-<PR number>/` on the same site and linked
  from a comment on the pull request, so an unmerged draft never overwrites the
  published notes. `preview-cleanup.yml` deletes the directory when the PR closes.

The build fails loudly (`-halt-on-error`), so a broken document breaks CI rather than
publishing a broken PDF — compile locally before pushing.

CI does not install `texlive-full`; it installs exactly the packages listed in the
template's `.github/texlive-packages.txt` into a cached tree. That manifest is
**shared**, so **adding a `\usepackage` to `TeX_Setup/packages.tex` means accounting
for it in the template**. A repository-local copy would override the shared one and
then have to be maintained separately; prefer adding upstream.

**Two things still need doing in the repository settings**, and neither can be done
from a commit: GitHub Pages has to be enabled and pointed at the `gh-pages` branch,
and Pages needs a first deployment to serve. The first push to `main` after the CI
lands does the latter.
