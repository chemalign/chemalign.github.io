# chemalign.github.io

The public website for **ChemAlign**, the CBRN robustness challenge at IJCNN 2027.

The page is a single self-contained `index.html`: no build step to run here, no dependencies, no
external requests. GitHub Pages serves it at <https://chemalign.github.io/>.

## Do not edit index.html by hand

It is generated. The source is `websites/chemalign_single.html` plus the edit list in
`websites/build_index.py`, both in the CBRNChallenge package; `build_site.py` produces this tree.
A hand edit here is lost on the next build.

## Updating the leaderboard

Scores live in the `window.SITE` object near the bottom of the generated page, which comes from the
source file. Add one entry per team to `leaderboard` there, rebuild, and open a pull request so
another organiser reviews the numbers before they go live.

## Starter kit and data

Distributed through a gated Hugging Face dataset; see the Data and Starter kit sections of the site.
