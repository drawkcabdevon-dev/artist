# artist — Skullabore Demo

Repository: [drawkcabdevon-dev/artist](https://github.com/drawkcabdevon-dev/artist)

An artist-first editorial/blog + merch demo site for Skullabore, the Bajan
artist behind "Nuh Tek Diss Easy" — the record that carried Barbados to #1 in
Trinidad & Tobago and onto five island charts in the same week.

**Front-end demo only.** There is no backend, database, checkout, or form
handling. The "SOUNDCLASH 246" album, its release date, cover, concept tracks,
bundles, merch, prices, bag, pre-save buttons, and forms are all design
concepts invented for this demo — nothing is for sale, pre-saved, submitted,
sent, or stored. The records, chart positions, play counts, and social handles
shown are real, as reported in December 2026 (see Credits / sources).

## Preview

- **GitHub Pages:** once Pages is enabled for this repository (Settings →
  Pages → deploy from the `main` branch, root folder), the site is served at
  <https://drawkcabdevon-dev.github.io/artist/>.
- **Locally:** open `index.html` in any modern browser, or serve the folder:

  ```sh
  python3 -m http.server 8000
  # then visit http://localhost:8000
  ```

The whole site is a single self-contained `index.html` (~1.8 MB) — every
image is inlined once as a WebP data URI and reused wherever it repeats, so
there are no asset files to deploy. The only network
dependency is the Archivo typeface from Google Fonts (with system-font
fallbacks if it cannot load); outbound links go to the artist's streaming and
social pages.

## What's on the page

- **Hero** — full-bleed video still with a mouse/touch reveal layer, a
  stills slideshow, chart highlights, and social handles.
- **The Story** — editorial write-up of the chart run, with parallax video
  stills and a subtle skull-head watermark.
- **Pinned horizontal rail** — four panels that travel sideways as you
  scroll, pinned until panel 04/04 completes, on desktop and mobile.
- **SOUNDCLASH 246 (concept album)** — a fake album release, clearly labelled
  concept/demo throughout: 3D-tilting cover with a vinyl that slides out, a
  live countdown to the concept date (Saturday 13 February 2027), an 8-track
  list (five real tracks with real Spotify plays, three marked concept),
  demo pre-save buttons, and concept bundles that feed the demo bag.
- **Merch** — concept pieces (246 Originals / Street Dance) in a swipeable
  rail with quick-view, size selection, and a working demo bag drawer.
  Nothing checks out.
- **Charts & plays** — the five island chart positions with play counts:
  257K Audiomack plays, 49,483 Spotify plays, playlist adds, and YouTube
  views, with animated counters.
- **Music** — the five real tracks with Spotify play counts and stream links.
- **Booking / join forms** — demo only; they build a copyable brief / show a
  confirmation in-page and send or store nothing.
- Social handles throughout: Instagram [@bimhallmusic](https://www.instagram.com/bimhallmusic/)
  (BimHall Music), Audiomack [@skullabore](https://audiomack.com/skullabore),
  Spotify (Skulla Bore), and the official video on YouTube.

Motion respects `prefers-reduced-motion`, and the layout is verified at
desktop and phone widths with no horizontal overflow.

## Credits / sources

- Chart positions as reported by BimHall Music, December 2026:
  #1 Trinidad & Tobago, #4 Grenada, #5 Guyana, #8 Barbados, #8 St. Vincent.
- Play counts, December 2026: [Audiomack](https://audiomack.com/skullabore/song/nuh-tek-diss-easy)
  (257K plays for "Nuh Tek Diss Easy", 1.73K playlist adds, 1.2K artist
  followers) and [Spotify](https://open.spotify.com/artist/2Cd7zK1LF7NcRS38u6wzw8)
  (per-track plays as listed on the page). "Wildside" YouTube views
  (101,233) reported by [@bimhallmusic](https://www.instagram.com/bimhallmusic/),
  22 December 2026.
- "Nuh Tek Diss Easy" released 6 August 2026, produced by Starpoint
  Productions. "Tightest V" (feat. Chiief Diin) on
  [Apple Music](https://music.apple.com/bb/album/tightest-v-feat-chiief-diin/6818885327?i=6818885568).
- Photographic stills are frames from the official
  ["Nuh Tek Diss Easy" video on YouTube](https://www.youtube.com/watch?v=4sZoxutf_Us).
- Product visuals and skull artwork are original illustrations made for this
  demo. This is not official artist branding.
