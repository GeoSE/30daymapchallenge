# 30 Day Map Challenge · Shelly Elbaz

My maps from the [#30DayMapChallenge](https://30daymapchallenge.com/), 2025 and 2026: remote sensing and GIS, mostly over Israel.

**Gallery:** https://geose.github.io/30daymapchallenge/

## Structure

```
index.html          the gallery (English / Hebrew)
preview.jpg         link-preview image (1200×630)
2025/ , 2026/
  images/           web versions (WebP, up to 2400 px)
  thumbs/           thumbnails (WebP, 720 px)
  full/             original files, full resolution
  videos/           animations (MP4)
```

## Adding or editing a map

The map list lives in the `DATA` object near the end of `index.html`, one entry per day:
`title`, `desc` and `credits` in `en` and `he`, plus `img`, `video`, `full`, `post` and `link` where relevant.
After changing it, add the matching files to `images/`, `thumbs/` and `full/`, and the web image's width and height to `DIMS` (key `"2026/05"` for 2026, day 5).

Themes by the #30DayMapChallenge. Maps © Shelly Elbaz.
