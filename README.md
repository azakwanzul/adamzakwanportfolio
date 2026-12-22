# Adam Zakwan Zulkifli, a wayang kulit story

A hand-drawn, scroll-driven portfolio. A paper wayang kulit puppet rides from Kota Bharu to KYUEM, flies to Boston, spends summers in Kuala Lumpur, sets up a night market of projects, shows off photos, and takes a bow.

Live: https://azakwanzul.github.io/adamzakwanportfolio/

## Files

- `index.html`: the whole site (Three.js r128 from cdnjs, everything else drawn in code)
- `photos/`: web-sized photos, camera and GPS data stripped
- `projects/`: screenshots for the project cards
- `miracle-on-ice/`: the built game, copied from its own project's `dist/`. After copying a new build, keep `sw.js` deleting only caches that start with `icerush-`, because every site on this domain shares its caches
- `resume.pdf`: the résumé behind the download button
- `thumb.jpg`: the link-preview image for LinkedIn and WhatsApp

## Editing

- Text for every card lives in the `CARDS` object near the top of the script. A card can also have `img` (a file in `projects/`), `links`, or `items` for several entries on one card.
- Photos and captions live in `PHOTOS`. Add a file to `photos/` and a line to the list.
- Visitor counter: create a free site on goatcounter.com, enable "Allow adding visitor counts on your website", and set `const GOAT='your-code'`.
- To swap the résumé, replace `resume.pdf` with a file of the same name.
