# Final project starter

This folder has everything you need to begin: the report template and the
data for all six menu questions. You don't need to download any data unless
you bring your own. The assignment page has the menu, the grading table, and
the due date. The final project is individual work, and AI is not allowed.

## Your data are already in data/

| Menu question         | File(s) in `data/`                               |
|-----------------------|--------------------------------------------------|
| Hurricane lizards     | `lizards.csv`                                    |
| Darwin's finches      | `finch_beaks_1975.csv`, `finch_beaks_2012.csv`   |
| Birds and city lights | `bird_collisions.csv`, `mp_light.csv`            |
| Fiddler crabs         | `pie_crab.csv`                                   |
| Sugar maples          | `hbr_maples.csv`                                 |
| Lake ice              | `ntl_icecover.csv`, `ntl_airtemp.csv`            |

`data/README.md` explains every column and its units. Keep the file(s) you
use and delete the rest. Bringing your own data? Put the file in `data/` and
describe it in `data/README.md` the same way.

## Get started

1. Create an empty GitHub repository and clone it into an RStudio project
   (Git and GitHub chapter). Copy everything in this folder except
   `final-project.Rproj` into it. The `.gitignore` is already set up.
   Commit and push.
2. Rename `Project_LastName.qmd` with your last name, then Render it once.
   It renders before you add anything.
3. Fill in the box at the top of the report: route, question, prediction,
   and your repository link.
4. Work through the report section by section. Each section starts with a
   comment saying what goes there and how many points it is worth.
5. When the analysis runs, record your packages in the Console:
   `renv::init()`, then `renv::snapshot()` after a successful render.

## What is here

- `Project_LastName.qmd`: the report template, one section per graded part.
- `data/`: the menu data, described in `data/README.md`.
- `references.bib`: the papers and datasets for all six menu questions.
  Only the ones you cite appear in your reference list; add your own as needed.
- `CHECKLIST.md`: the eight graded parts, to tick off as you go.
- `figures/`: a place for figures you export with `ggsave()`, if you want to.
- `.gitignore`: keeps RStudio and renv clutter out of your repository.

## Before you submit

Commit and push your work, and check that the repository link is in the
report. Restart R, then Render. Zip the whole project folder as
`Project_LastName.zip`, with your `.qmd`, `.html`, `references.bib`, `data/`,
`renv.lock`, `.Rprofile`, `renv/activate.R`, and `.gitignore`
(not `renv/library/`).
