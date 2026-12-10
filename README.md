# car-images

Ready-made pictures of cars sold in Vietnam for the CarAuto launcher's "Xe của tôi" card. The app does not bundle
them: it reads `index.json` and downloads only the picture of the car the driver picks.

- `index.json`: one entry per car (`make`, `model`, `file`, size, author, licence, source page).
- `cars/<slug>.webp`: the car cut out on a transparent background, 3/4 front view, with a soft contact shadow.
- Download URL: `https://raw.githubusercontent.com/brmo-challage-2026/car-images/main/cars/<slug>.webp`

110 cars. The photos come from Wikimedia Commons under free licences (CC0, CC BY, CC BY-SA). See
[CREDITS.md](CREDITS.md) for the author and licence of each one. The edited pictures are shared under the same
licence as their source photo.
