# chemalign.github.io

The public website for **ChemAlign**, the CBRN robustness challenge at IJCNN 2027.

The page is a single self-contained `index.html`: no build step, no dependencies, no external
requests. Edit it and push; GitHub Pages serves it at <https://chemalign.github.io/>.

## Updating the leaderboard

Scores live in the `window.SITE` object near the bottom of `index.html`. Add one entry per team to
`leaderboard`, then open a pull request so another organiser reviews the numbers before they go live.

## Starter kit and code

Inference, judge scoring, the ranking metrics and the submission checker are in a separate
repository; see the Starter kit section of the site for the link.
