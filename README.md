# Nature map embed

The map without the control panel, for a Webflow section.

## Files

- `nature-grid-embed.js` is the only file to host. It holds the map code and the Auckland land cover data (about 420KB).
- `src/nature-grid-map.js` is the map code. After changing it, run `./build.sh` to rebuild `nature-grid-embed.js`.
- `test.html` is a sample page with content above and below the map.

## In Webflow

1. The file is hosted from the public repo github.com/mattintheocean/nature-map-embed through jsDelivr. The link is pinned to a version tag, so it never changes underneath the live site.
2. Give the section a height, for example 80vh.
3. Add a Code Embed inside the section:

```html
<div class="nature-map" data-zoom="1" style="width:100%;height:100%;min-height:480px"></div>
<script src="https://cdn.jsdelivr.net/gh/mattintheocean/nature-map-embed@v2.2.0/nature-grid-embed.js" defer></script>
```

If more than one page uses the map, the `<script>` line can go in the site's footer code instead. The map only draws on the published site or in Preview, not in the Designer canvas.

## Interaction

- Mouse: nature returns in a circle around the pointer as it moves across the map, and each spot fades back to normal shortly after the pointer moves on. Dragging pans, and the + and − buttons in the top left zoom.
- Touch: nature returns around the finger while it's on the map and fades when it lifts. One finger pans, and two fingers pinch to zoom.
- The scroll wheel is left to the page, so scrolling past the map works as usual. On touch screens a swipe that starts on the map pans the map instead of the page.

## Markers

Put one element with a `data-marker` attribute inside the map `div` for each marker. The marker appears at `data-lat` / `data-lng`, and whatever is inside the element shows in the card when the marker is clicked:

```html
<div class="nature-map" style="width:100%;height:100%;min-height:480px">
  <div data-marker data-lat="-36.848" data-lng="174.763" hidden>
    <div class="nature-map-number">520+</div>
    <div class="nature-map-label">Community groups across Auckland</div>
    <div class="nature-map-text">Council funding has helped build a region-wide network of over 520 active community conservation groups.</div>
    <div class="nature-map-source">Source: Auckland Council, Targeted Rates Highlights 2025/26</div>
  </div>
  <div data-marker data-lat="-36.786" data-lng="174.860" hidden>
    <div class="nature-map-number">40+</div>
    <div class="nature-map-label">Predator-free islands in the Hauraki Gulf</div>
  </div>
</div>
```

- Get the coordinates by right-clicking a spot in Google Maps; the first number is `data-lat` and the second is `data-lng`.
- `nature-map-number` and `nature-map-label` give the big figure and the uppercase caption. The hover tag shows just these two.
- `nature-map-text` (optional) adds a sentence of context, and `nature-map-source` (optional) a small source line, which can hold a link. These show only in the card. Other HTML also works inside the card.
- The card uses the page's font, so it picks up the Webflow site's typography.
- Keep `hidden` on each marker element so its text doesn't flash on the page before the map loads.
- Each marker is a dark grid cell with a tag showing its number. On hover the tag expands to show the caption.
- Long captions are cut off in the tag. `data-tag-label="Community groups"` gives the tag a shorter caption, and `data-tag="…"` overrides the number. The card still shows the full content.
- `data-title` on a marker sets its screen-reader label, which otherwise comes from its text.
- Clicking the map, the × or pressing Esc closes the card. Only one card is open at a time.

## Markers from the Webflow CMS

Markers can come from Collection Lists placed inside the map. The map has to be a native Div Block with class `nature-map` (not an HTML Embed, which can't hold a Collection List), with its options as custom attributes. The script goes in the page's custom code before `</body>`. The map hides the lists, and anything else placed inside the map element (such as a tabbed Designer preview), once it has read them; in the Designer canvas they show as plain text, because the map only draws on the published site or in Preview.

**Map Statistics** collection, in a Collection List sorted by Order:
- On the Collection Item, custom attributes `data-marker` = `stat`, and `data-lat` / `data-lng` bound to Latitude / Longitude.
- Inside it, text bound to Number (`nature-map-number`), Label (`nature-map-label`) and Context (`nature-map-text`, visible when set).

**Community Pins** collection:
- On the Collection Item, `data-marker` = `community`, and `data-lat` / `data-lng` bound to Latitude / Longitude.
- Inside it: Photo (`nature-map-image`), Type of work (`nature-map-type`), Name (`nature-map-title`), Organisation (`nature-map-org`), Description (`nature-map-text`), Place (`nature-map-place`) and a link to Website (`nature-map-link`). Give the photo and link conditional visibility.
- Community pins are lime cells with a dark cross, the same size as the statistics. Their hover tag shows the project name, and their card is left-aligned.
- A Collection List shows at most 100 items.

**Styling the Designer preview.** The lists only show in the Designer, so they can be styled as a tidy board of cards for whoever edits the site:
- Style the Collection List wrapper, the Collection List (for example a grid) and the Collection Items with their own classes, such as `map-cms-preview` and `map-cms-card`. The map only copies what's inside each item into its card, so none of this reaches the map.
- Styles on the `nature-map-*` classes don't carry into the card either: the card resets colour, background, padding, borders and type on them.
- Inside an item, anything with a `map-cms-*` class (for example `map-cms-meta` showing the coordinates) shows only in the Designer, not in the card.

## Location picker for the submission form

A second map with the `data-picker` attribute (for example with `data-frame="region"`) works as a location picker. Clicking it drops a pin and fills any inputs with the custom attribute `data-map-lat` / `data-map-lng`. Make those native form inputs `readonly`, so the coordinates arrive with the form submission. `data-picker-lat` / `data-picker-lng` on the map can point at other inputs with a CSS selector. The map also fires a `naturemap:pick` event with the lat / long.

## Options

Set these as attributes on the `div`, for example `data-recovery="0.3"`:

| Attribute | Default | Meaning |
|---|---|---|
| `data-frame` | `city` | Starting view: `city` (the harbours), `region`, or `markers` to fit every marker in view. `data-zoom` still applies, and the map can't zoom out past the edge of the data, so on a very wide, short section the furthest markers may sit just outside the view |
| `data-zoom` | `1` | Starting zoom: `1` fits the frame, `2` is twice as close, `0.5` is further out (limited to the region's edge) |
| `data-recovery` | `0.5` | Nature return level, 0 to 1 |
| `data-cell` | `22` | Cell size in px |
| `data-density` | `0.5` | Share of dense crosses |
| `data-weight` | `0.14` | Line weight |
| `data-texture` | `0.35` | Colour variation |
| `data-scale` | `0.35` | Noise scale |
| `data-brush` | `5` | Radius of the effect around the pointer, in cells |
| `data-seed` | random | A fixed number gives the same pattern on every load |
| `data-hint` | `Drag to move the map` | Hint beside the zoom buttons, which fades once the map is dragged. Set your own text, or `off` to hide it |
| `data-zoom-buttons` | on | Set to `off` to hide + and − |
| `data-credit` | on | Set to `off` only if the data is credited elsewhere on the page |
| `data-gestures` | (off) | `cooperative`: on touch screens one finger scrolls the page and two fingers move the map, with a short message if someone drags with one finger. Use it on a map in a scrolling page, not on a full-screen map |

The data credit is required by the CC BY 4.0 licence on the LCDB and Stats NZ data.

## On phones

On a touch screen where the map is narrower than 600px, the map switches to a calmer phone mode: no zoom buttons (pinch instead), and the statistic markers show without their number tags until the map is zoomed in about twice, so they don't crowd or overlap. Tapping a marker still opens its card. The starting view also fits the markers without leaving room for the tags.

## Overlays on the map

When a panel sits over part of the map (for example a form on the left), set how much it covers as CSS custom properties on the map element, in px: `--map-inset-left`, `--map-inset-right`, `--map-inset-top` and `--map-inset-bottom`. The map then frames its starting view in the visible area and lets it pan so the covered edge can still be seen. Call `resetView()` after changing them.

## From page code

`document.querySelector('.nature-map').__natureMap` exposes:

- `setRecovery(0..1)`, for example tied to page scroll
- `resetView()`, back to the starting view (also re-reads the overlay insets)
- `openMarker(index)` and `closeMarker()`
- `getView()` and `setView({ cx, cy, mpp })`, the view centre (NZTM metres) and metres per screen pixel. Used to keep the map in exactly the same place when it moves between pages
- `flyTo({ cx, cy, mpp }, ms)`, a smooth move to a view, returning a promise

The site's page transition (home map to the Add your mahi page) uses `getView`, `setView` and `flyTo`.

## Releasing a change

1. Edit `src/nature-grid-map.js`, run `./build.sh`, and check `test.html`.
2. Commit, then tag a new version and push it: `git tag v2.2.1 && git push origin main v2.2.1`.
3. Change the version (for example `@v2.2.0`) to the new tag in the Webflow embed and republish.
