# The Seafood Compass

An interactive seafood understanding platform. It surfaces the fish that add the
most omega-3 to your week and adapts recommendations to real household
constraints (budget, kids, cooking confidence, taste, pregnancy, sustainability).

Built as the product companion to a consumer-segmentation study of US seafood
consumers. The simulator makes the study's persona logic tangible: instead of one
"average consumer" message, it names the specific barrier a person faces and
points to species that fit.

## Features

- **Interactive gallery** of 20 everyday species, sorted so the strongest
  omega-3 sources sit up top.
  - **Hover / focus:** a nutrition snapshot (omega-3, protein, calories per 100 g).
  - **Click / Enter:** a full read-out with omega-3 density, mercury tier, price,
    plain-language health benefit, and two simple recipes.
- **Constraint simulator** with six toggles that filter and re-rank the species,
  resolve the closest consumer persona, and explain the reasoning live.
- Keyboard operable, visible focus states, reduced-motion respected, responsive
  to mobile.

## Run locally

It is a single static file with no build step. Either open `index.html` directly
in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

Step-by-step instructions are in [DEPLOY.md](DEPLOY.md).

## Structure

```
seafood-compass/
├── index.html      the entire app (HTML + CSS + JS, no dependencies to install)
├── README.md
├── DEPLOY.md       GitHub Pages deployment guide
├── LICENSE
└── .nojekyll       tells GitHub Pages to serve files as-is
```

## Data note

Nutrition values are per 100 g cooked, approximate, and included for
demonstration. Verify against USDA FoodData Central before any non-prototype use.

## License

MIT. See [LICENSE](LICENSE).
