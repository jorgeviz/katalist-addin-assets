# katalist-addin-assets

Public ribbon icons for the Katalist Word add-in.

Office on the web fetches and caches add-in icons through Microsoft's servers, which can't reach
`https://localhost`. So the add-in manifest points its icon URLs at this repo's GitHub Pages site:

    https://jorgeviz.github.io/katalist-addin-assets/icons/<name>.png

| File | Used for |
| --- | --- |
| `icons/ross-{16,32,64,80,128}.png` | Ross button, add-in icon (`IconUrl` 32, `HighResolutionIconUrl` 64) |
| `icons/socrates-{16,32,64,80,128}.png` | Socrates button |

The files are generated from the (private) katalist-demo repo
(`katalist-addin/scripts/make_socrates_icons.py --publish <this repo>`). This repo holds nothing else.
