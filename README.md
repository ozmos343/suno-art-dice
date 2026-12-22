# suno art dice

art dice for Suno (the AI music generator): a slot machine for style
prompts. it mashes genre lanes, aesthetics, instruments, vocals,
production, mood, rhythm, era, structure metatags, and wildcards into
a style prompt under Suno's ~1000-character limit, ready to paste in.

live at https://suno-art-dice.toys.casuconsulto.click
(also https://ozmos343.github.io/suno-art-dice/)

## what it does

- **roll**: fill every slot at random, or reroll single slots; lock the
  slots you like and they hold through rerolls. an optional theatrical
  slot-machine mode rolls fullscreen wheels at randomized rates (tap or
  Esc to skip).
- **templates**: built-in slot layouts (e.g. "mash two genres", a
  circus/vaudeville lane), plus your own, saved in `localStorage`.
- **history + favorites**: past prompts are kept locally (last 60);
  star the good ones.
- **dataset browser**: browse and search the full tag dataset the dice
  roll from.
- **expansion**: turn the rolled tags into the structured prose
  description Suno itself outputs after a generation (genre
  constituents, instruments, vocal, production, mood, arc). local
  expansion always works in the page; an optional hosted expansion
  routes through oz's agent harness after a passcode login (24-hour
  session, stored only in the browser).

the dataset merges the Every Noise at Once genre list (Glenn McDonald,
6,280 genres) with curated world/micro genres and Suno tag
vocabularies — roughly ten thousand tags across the slot categories.
not literally every genre on earth. yet.

## structure

```
index.html          the page
assets/app.js       dice, templates, history, expansion, dataset browser
assets/style.css    styles
assets/data.json    the tag dataset the dice roll from
tools/build_data.py rebuilds assets/data.json from its sources
```

## run / rebuild

no build step; serve statically:

```
python3 -m http.server 8000
# then open http://localhost:8000
```

to rebuild the dataset (the Every Noise parts are read from a local
`data-parts/` directory if present):

```
python3 tools/build_data.py
```

## status / notes

a toy, in the good sense: built to be played with. this repo keeps
relative asset paths so it works from the GitHub Pages subpath; the
toys deployment uses absolute paths.

- [docs/history.md](docs/history.md) — dataset history moved out of
  this readme
