# HCC @ UT Dallas

The website of the Human-Centered Computing group at The University of Texas at Dallas.

Live site: https://hcc-utd-tx.github.io/

## How it is built

A plain static site with no build step. GitHub Pages serves the files in this repository as they are.

- `index.html`: the whole page (faculty, PhD students, community)
- `styles.css`: all styling, including the night and daylight themes
- `img/`: faculty photos; `img/students/`: student photos
- `favicon.png`: the HCC mark
- `404.html`: shown for any address that does not exist

## Editing

- **Faculty**: each person is one `<li class="person">` block in `index.html`, in alphabetical order by last name. Photos are square-cropped JPEGs in `img/`.
- **Students**: each student is one `<li class="student">` block, also by last name. The coloured square before a name marks the lab (`lab-hexd`, `lab-ding`, `lab-guo`, `lab-de4m`, `lab-iris`, `lab-cvmc`, `lab-irvl`). A student without a photo uses the `avatar blank` block with the HCC mark and initials.

Changes pushed to `main` are published automatically within a minute or two.
