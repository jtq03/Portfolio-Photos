# Portfolio photos

591 photos Jake picked himself, already resized for the web. Use these files as they are:
don't re-judge the picks and don't ask for the full-size originals (they are about 40GB in iCloud).

- `photos.json`: one record per photo. Build galleries from this, not from folder listings.
- `photos/<album>/<name>.webp`: 2400px long edge, for the full view.
- `thumbs/<album>/<name>.webp`: 800px long edge, for grids. Load these first and lazy-load the rest.

Files are sRGB with location and other embedded metadata removed.

## Record fields

`id`, `album` (slug), `albumTitle`, `place` (rolls albums up for a map; null for Bernese, My Dogs,
Brute Jeep and Porsche Kitchener), `src`, `thumb`, `width`, `height` (of `src`), `taken` (local time,
no timezone), `camera`, `hero`, `sourceRel` (original file, for tracing only; don't show it).

`src` and `thumb` are relative to this folder, so prefix them with wherever it is served from.
Set width and height on images to avoid layout shift.

## Good to know

- The only cover Jake has chosen is `oslo/dsc01683` (`hero: true`). Pick the others provisionally or ask him.
- 19 shots appear more than once as different edits (for example `lake-como/dsc04306` and
  `new-edit-como/dsc04306`). When albums are merged by `place`, they will sit side by side. Ask Jake which to keep.
- Ask Jake about public album names. Some are folder names, such as "New Edit Como",
  "Jake Banff" and "Copenhagen With Alexa (Visit 3)".
