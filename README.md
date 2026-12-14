# humanpercentile.com

Medzinárodná (anglická) verzia **porovnajsa.sk**.

Obsah sa sem nepíše ručne: workflow `.github/workflows/mirror.yml` každých 15 minút skopíruje web z
[martinbezuch-lang/martin-bezuch-lokality](https://github.com/martinbezuch-lang/martin-bezuch-lokality),
prepíše adresy na humanpercentile.com a zverejní ho vo vetve `gh-pages` (GitHub Pages, doména humanpercentile.com).

Angličtinu a značku „Human Percentile“ zapína za behu súbor `hp.js` podľa domény.
