# Per-Status Overlay Overrides

Each individual status overlay under `use_overlays` (and `movie_new_release`) now supports a set of optional override keys that let you customize the appearance and position of that overlay independently from the global `overlay_settings` values.

These keys are all **optional**. If omitted, the global `overlay_settings` values are used as defaults.

---

## Applicable Sections

All 10 status overlays under `status_overlay > use_overlays`:

- `upcoming_series`
- `new_series`
- `new_airing_next`
- `airing_series`
- `airing_today`
- `airing_next`
- `ended_series`
- `canceled_series`
- `returning_series`
- `returns_next`

And the movie overlay:

- `movie_new_release`

---

## Backdrop Size Overrides

Override the size of the colored/image backdrop for this status only.

| Key | Type | Description |
|---|---|---|
| `back_width` | integer | Width of the overlay backdrop in pixels |
| `back_height` | integer | Height of the overlay backdrop in pixels |
| `back_radius` | integer | Corner radius for rounded backdrop corners |

**Example** — give `returning_series` a wider backdrop:

```yaml
use_overlays:
  returning_series:
    use: True
    back_color: "#103197"
    text: "R E T U R N I N G"
    font_color: "#FFFFFF"
    back_width: 600      # overrides global back_width for this status only
    back_height: 65
    back_radius: 20
```

---

## Backdrop Image

Replace the solid color backdrop with a custom image file for a specific status.

| Key | Type | Description |
|---|---|---|
| `backdrop_image` | string | Path to the image file (as Kometa sees it) to use as the backdrop |

When `backdrop_image` is set, an additional image overlay entry is written to the YAML and placed behind the text overlay. The image is rendered in the `status_bg` overlay group, while the text remains in the `status` group.

**Example** — use a custom banner image for `airing_series`:

```yaml
use_overlays:
  airing_series:
    use: True
    back_color: "#003880"
    text: "A I R I N G"
    font_color: "#FFFFFF"
    backdrop_image: config/overlays/airing-banner.png
```

> **Note:** Set `use_backdrop: false` in `overlay_settings` if you don't want the default solid-color rectangle behind the text when using `backdrop_image`.

---

## Backdrop Image Position (`bd_` prefix)

When using `backdrop_image`, these keys control where the image is placed on the poster. They are completely independent from the text overlay position.

| Key | Type | Values | Description |
|---|---|---|---|
| `bd_horizontal_align` | string | `left`, `center`, `right` | Horizontal anchor for the backdrop image |
| `bd_vertical_align` | string | `top`, `center`, `bottom` | Vertical anchor for the backdrop image |
| `bd_horizontal_offset` | integer | ≥ 0 | Horizontal offset in pixels from the anchor |
| `bd_vertical_offset` | integer | ≥ 0 | Vertical offset in pixels from the anchor |

Falls back to global `horizontal_align`, `vertical_align`, `horizontal_offset`, `vertical_offset` from `overlay_settings` if not set.

**Example:**

```yaml
use_overlays:
  airing_series:
    use: True
    back_color: "#003880"
    text: "A I R I N G"
    font_color: "#FFFFFF"
    backdrop_image: config/overlays/airing-banner.png
    bd_horizontal_align: center   # place the image centered
    bd_vertical_align: top
    bd_horizontal_offset: 0
    bd_vertical_offset: 20        # push image down 20px from the top
```

---

## Text Overlay Position (`text_` prefix)

Override where the text label sits on the poster for this status only, independently from the backdrop image position.

| Key | Type | Values | Description |
|---|---|---|---|
| `text_horizontal_align` | string | `left`, `center`, `right` | Horizontal anchor for the text overlay |
| `text_vertical_align` | string | `top`, `center`, `bottom` | Vertical anchor for the text overlay |
| `text_horizontal_offset` | integer | ≥ 0 | Horizontal offset in pixels from the anchor |
| `text_vertical_offset` | integer | ≥ 0 | Vertical offset in pixels from the anchor |

Falls back to global `horizontal_align`, `vertical_align`, `horizontal_offset`, `vertical_offset` from `overlay_settings` if not set.

**Example** — shift only the text down to sit on top of a backdrop image:

```yaml
use_overlays:
  airing_series:
    use: True
    back_color: "#003880"
    text: "A I R I N G"
    font_color: "#FFFFFF"
    backdrop_image: config/overlays/airing-banner.png
    bd_vertical_offset: 15        # image sits 15px from top
    text_vertical_offset: 22      # text sits 22px from top, centered on the image
```

---

## Full Example — Custom Status with Image Backdrop

```yaml
status_overlay:
  overlay_settings:
    horizontal_align: center
    vertical_align: top
    horizontal_offset: 0
    vertical_offset: 38
    back_width: 475
    back_height: 55
    back_radius: 30
    # ... other global settings ...

  use_overlays:
    returning_series:
      use: True
      back_color: "#103197"
      text: "R E T U R N I N G"
      font_color: "#FFFFFF"
      # Per-status overrides:
      back_width: 520              # wider backdrop for this status
      back_height: 60
      back_radius: 15
      backdrop_image: config/overlays/returning-banner.png
      bd_horizontal_align: center
      bd_vertical_align: top
      bd_horizontal_offset: 0
      bd_vertical_offset: 30      # image 30px from top
      text_horizontal_align: center
      text_vertical_align: top
      text_horizontal_offset: 0
      text_vertical_offset: 38    # text 38px from top, on top of image
```

---

## movie_new_release

The same set of override keys are available under `movie_new_release`:

```yaml
movie_new_release:
  use: true
  new_movie_save_folder: /path/to/folder
  days_to_consider_new: 90
  use_backdrop: true
  back_color: "#008001"
  text: "N E W  R E L E A S E"
  font_color: "#FFFFFF"
  # Per-movie overrides:
  back_width: 500
  back_height: 60
  back_radius: 20
  backdrop_image: config/overlays/new-release-banner.png
  bd_horizontal_align: center
  bd_vertical_align: top
  bd_horizontal_offset: 0
  bd_vertical_offset: 25
  text_horizontal_align: center
  text_vertical_align: top
  text_horizontal_offset: 0
  text_vertical_offset: 35
```

---

## Key Relationships Summary

| Goal | Keys to use |
|---|---|
| Change backdrop size for one status | `back_width`, `back_height`, `back_radius` |
| Use a custom image as backdrop | `backdrop_image` |
| Move the backdrop image independently | `bd_horizontal_align`, `bd_vertical_align`, `bd_horizontal_offset`, `bd_vertical_offset` |
| Move the text label independently | `text_horizontal_align`, `text_vertical_align`, `text_horizontal_offset`, `text_vertical_offset` |
| Move both image and text together | Use `bd_` and `text_` with the same values |
