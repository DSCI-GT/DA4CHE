# DA4CHE — released editions

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21892698.svg)](https://doi.org/10.5281/zenodo.21892698)

Published editions of **Data Analytics for Chemical Engineers**, the course book for
ChBE 4745/6745 at the Georgia Institute of Technology. Part of the [Graduate Certificate in
Data Science for the Chemical Industry](https://www.chbe.gatech.edu/graduate-certificate-data-science-chemical-industry).

Read it: **<https://dsci-gt.github.io/DA4CHE/stable/>**

## This repository holds releases, not development

Day-to-day work happens in [`medford-group/DA4CHE`](https://github.com/medford-group/DA4CHE),
whose in-progress build is published at
<https://www.medford.chbe.gatech.edu/DA4CHE/>. That copy changes often and without notice.

This repository receives a snapshot only when an edition is published, so between releases it
sits exactly at the last one. Nothing here is edited directly — every commit arrives from the
development repository.

**Please open issues and corrections against the
[development repository](https://github.com/medford-group/DA4CHE/issues).**

## Editions

Each edition is identified by year and month and lives at a URL that does not change.

| Edition | Semester | Published | Patch | DOI | Read |
|---|---|---|---|---|---|
| [`v2026.08`](https://github.com/DSCI-GT/DA4CHE/releases/tag/v2026.08) | Fall 2026 edition | 2026-08-11 | — | [10.5281/zenodo.21892699](https://doi.org/10.5281/zenodo.21892699) | [read](https://dsci-gt.github.io/DA4CHE/v2026.08/) |

Older editions are pruned from the website once four newer ones exist; their full HTML and PDF
remain attached to the corresponding release below.

## How versioning works

- **Editions** are `vYYYY.MM` — for example `v2026.08`, the Fall 2026 edition. A new edition is
  published when content changes materially: a rewritten chapter, a restructured section,
  changed problem-set numbering.
- **Patches** are corrections — a typo, a dead link, a code cell that stopped working, a wrong
  numeric result. A patch does **not** create a new edition. It is absorbed into the most
  recent one, at the same URL, and tagged `vYYYY.MM.N`.

Because a patch republishes an edition in place, every page of a patched edition carries a
banner naming its patch level and the date it was applied, and
[`versions.json`](https://dsci-gt.github.io/DA4CHE/versions.json) records the same. If you need
a byte-for-byte fixed copy, use the archive attached to the release rather than the live site.

## Citing

Cite the edition you used. Each edition has one GitHub release; patches update that release's
notes and assets rather than adding new ones. See `CITATION.cff`.

## License

Copyright © 2026 A. J. Medford, Georgia Institute of Technology.

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — share and adapt for
any purpose, including commercially, provided you give credit, link to the license, and
indicate whether changes were made. Full terms in `LICENSE.txt`.

Suggested attribution:

> A. J. Medford, *Data Analytics for Chemical Engineers*, edition `vYYYY.MM`, Georgia Institute
> of Technology. <https://dsci-gt.github.io/DA4CHE/> Licensed under CC BY 4.0.
