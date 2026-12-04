# One Window

A study game for Global Studies 7: Christianity, religion in four buildings, and
race in the story of the world and of God. Each right answer sets a piece of
colored glass in a church window: three tall windows of seven, four and seven
panes, and a rose above them. Live at
<https://andresmessina-sdg.github.io/one-window/>.

## Updating the game

If `index.html` is replaced with a new version, run:

```bash
python3 tools/localize.py
```

It swaps the Google Fonts link for `fonts/fonts.css` and downloads any font the
new page needs into `fonts/`. Players' browsers then load the game entirely from
this site. Commit `index.html` with anything new in `fonts/`.
