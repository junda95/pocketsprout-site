# Pocket Sprout Studio

Public website for Pocket Sprout Studio, a small indie mobile game studio in Singapore. The legal entity is THE CARROT STUDIO PTE. LTD.

The site is plain HTML and CSS. It has no tracking scripts and no cookies. The home page hero is a responsive illustration served as WebP at 800, 1600, and 2400 widths.

## app-ads.txt

AdMob verification reads [`/app-ads.txt`](app-ads.txt) from the domain root. The file is plain text. Add more authorized-seller lines under the existing Google line when AppLovin, Mintegral, or Unity Ads accounts are ready.

## Local preview

```sh
python3 serve.py
```

Then open `http://127.0.0.1:8000/`. `/app-ads.txt` is served as `text/plain`.

## Pages

- `/` home, game grid, and contact
- `/games/*.html` one page per game
- `/privacy.html` links to published privacy policies
- `/app-ads.txt` authorized sellers
