# Overlay Translation Testset

Image testset for overlay translation, Vietnamese (vi) and Thai (th) content.

## Structure

```
vi/   Vietnamese images (5 vertical text + 5 food menu)
th/   Thai images (5 vertical text + 5 food menu)
```

File naming:

- `VI_NNN.jpg` — Vertical Text category (stacked / rotated vertical script on real-world signs)
- `FM_NNN.jpg` — Food Menu category (menu boards / price lists with dish names + prices)

`manifest.csv` lists every image with category, language, content description and source.

## Categories

- **Vertical Text** — real-world signboards where the text runs vertically
  (letter- or word-stacked panels, projecting LED signs, pawnshop/pillars, café banners).
- **Food Menu** — photographed menu boards / price lists (dish names + prices).

## Sources & licensing

- 14/20 images from [Pexels](https://www.pexels.com) (free to use under the Pexels License).
- The remaining images were collected from public web sources (sign-shop portfolios,
  Wongnai) for research/testing purposes; per-file source links are in `manifest.csv`.
  For any commercial use, re-verify the license of the non-Pexels files.

Some images were cropped to remove third-party watermarks or to focus the vertical
sign; crops are noted in `manifest.csv`.
