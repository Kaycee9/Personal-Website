# Kelechi Chibundu: personal website

A plain HTML site (no build step). Everything lives in `index.html`.

## Files
- `index.html`: all content and styling
- `images/`: photos (profile.jpg is the top photo, smile.jpg is the contact photo)
- `Kelechi-Chibundu-CV.pdf`: the Download CV button. Replace it with a new PDF of the same name to update.

## Common edits (open index.html and search for the text)

**Add an update:** search for `id="updates"`. Add a line inside the right year's list:
`<li>Your update here.</li>`
For a new year, copy a tab button (`<button ... id="t2026" ...>`) and its matching `<div ... id="p2026" ...>` panel,
change the year in all places, and keep only the newest year without the `hidden` attribute.

**Add a photo to the carousel:** put the photo in `images/` (about 1400px wide, JPG), then search for `id="track"` and copy one `<figure class="slide">...</figure>` block, changing the image name, title and caption.

**Change the headline or intro:** search for `<h1>` and `class="lede"`.

**Change colours:** search for `:root` at the top. `--purple` is the accent colour.

## Publishing changes
Save the file, commit and push to GitHub (or edit on github.com). Netlify rebuilds the site automatically within about a minute.
