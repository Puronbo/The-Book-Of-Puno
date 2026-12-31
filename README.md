# Mathematics Geometry Science Physics Mathematics

by Michael Grafiel S. Puno

The order of the words is the order in which the thoughts occurred, as complements.

Note: `S.` stands for `Sayson`.

DOI: 10.5281/zenodo.25820755
Record: https://zenodo.org/records/25820755

## Application feasibility: titled full names as identities

This note checks if the title and the full name can be used as an identity:
one stable label for the work and for the author.

### The two parts are different identities

| Part | Value | Length | ASCII only | Use |
|---|---|---|---|---|
| Work title | Mathematics Geometry Science Physics Mathematics | 48 | yes | title, file name, citation title |
| Author name | Michael Grafiel S. Puno | 23 | yes | byline, copyright, citation author |

The title names the work. The name names the person. Do not join them
into one identity string. A work title changes with each work. A person
name stays the same across works.

### Facts in this project — checked

- The full author name appears in two forms in this folder:
  `Michael Grafiel Sayson Puno` and `Michael Grafiel S. Puno`.
- `Michael Grafiel Sayson Puno` is used in `The-Book-Of-Puno` README,
  license, and citation. `Michael Grafiel S. Puno` is used in
  `Clay-millennium-prize-proofs` and `Universal-Novelty-Hyperbolic`.
- Both forms are plain ASCII with only letters, spaces, and one period.
  They work in file names, URLs, git metadata, and package metadata.
- The title is plain ASCII with only letters and spaces. It works in file
  names and URLs. File names use hyphens between words.
- No form has commas, quotes, or symbols that need escaping.

### Where a titled full name works as an identity — `exact`

- Book cover, title page, and README title: use the title as written.
  The order of the words is the order in which the thoughts occurred,
  as complements.
- Copyright line: `Copyright © 2026 Michael Grafiel S. Puno`.
- Citation and BibTeX: keep one author form in every record. Put the
  title in the `title` field and the name in the `author` field.
- Git author: `git config user.name` takes the name; git also needs an
  email. The name alone is not a full git identity.
- File names: lower-case, hyphen-separated:
  `mathematics-geometry-science-physics-mathematics.md`.
- Web slugs and repository names: the same hyphen form works, but it is
  long. A short handle, such as the existing `Puronbo`, is easier for
  URLs.

### Limits and risks — `rhyme` or no

- The short form `S.` stands for `Sayson`. It is not a legal name by
  itself. Identity checks on banks, legal records, and some publishers
  want the spelled name. Use `Michael Grafiel Sayson Puno` there.
- Two author forms look like two people to search engines, citation
  indexes, and credit systems. Pick one canonical form for new works.
  For this work, use the form on its title page:
  `Michael Grafiel S. Puno`.
- A 48-character title is grammatical but long for a book spine, a DOI
  landing page, and a file name. Keep the full title as the identity.
  Allow a short form where space is tight, and state it in the front
  matter.
- No title is unique. "Mathematics Geometry Science Physics Mathematics"
  will not be unique as a key. Identity needs a second key for lookups:
  author name plus title, or a DOI or URL.
- A title is not a person name. Do not use the title as the author
  identity in forms that ask for a legal name.

### Recommendation — `exact` as text identity

1. Use the title `Mathematics Geometry Science Physics Mathematics` for
   the work, with the word order kept as given.
2. Use `Michael Grafiel S. Puno` as the author on this work.
3. Use `Michael Grafiel Sayson Puno` where a full legal name is needed.
4. State in the front matter that `S.` stands for `Sayson`: done in this
   document.
5. Keep one canonical author form per work, and do not mix both forms in
   one record.

Feasible: yes, for text, files, web pages, and citations. Not enough
alone for legal or bank identity checks. Use the spelled name there.

---

# The-Book-Of-Puno
**Derivatives as Folds, Integrals as Unfolds, and Creases as Primary Objects**

**Author**: Michael Grafiel Sayson Puno  
**Version**: 1.0 (July 2026)  
**License**: Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## Overview
This repository contains the complete work *The Book of Puno* — a geometric reframing of calculus operations. Differentiation is viewed as *folding* (compression to local slope information), and integration as *unfolding* (expansion to global structure). The 90-degree crease (e.g., the graph of |x|) is the central visual and mathematical anchor.

The project includes:
- The full paper
- Code for visualizations and experiments
- Supporting images and data from toy experiments

## Core Intuition
Imagine folding the graph of |x| at the 90-degree crease. This reveals the set of possible slopes (subdifferential). Unfolding local slopes reconstructs the global function. This perspective unifies classical calculus with modern applications in neural networks (ReLU layers as folding operations).

## Contents
- Main paper (Markdown)
- Ready-to-read PDF
- Generates the key 90-degree crease visualization
- and experiment scripts — Reproducible code from the work
- Images — Plots and figures used in the paper

## How to Use
1. Open `The Book of Puno.pdf` to read the paper.
2. Run `python fold_visual.py` to see the core 90-degree fold intuition (requires numpy + matplotlib).
3. Explore experiments in the provided scripts.

## License
**Creative Commons Attribution 4.0 International (CC BY 4.0)**  
You are free to share and adapt this work for any purpose, including commercial use, **as long as you give appropriate credit** to Michael Grafiel Sayson Puno.  
Full license: https://creativecommons.org/licenses/by/4.0/

Copyright © 2026 Michael Grafiel Sayson Puno

## Citation
```bibtex
@misc{puno2026folding,
  author       = {Puno, Michael Grafiel Sayson},
  title        = {Folding Calculus: Derivatives as Folds, Integrals as Unfolds, and Creases as Primary Objects},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.21221044},
  url          = {https://github.com/Puronbo/folding-calculus}
}
