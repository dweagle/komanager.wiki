# KoManager Wiki

KoManager generates customized YAML overlay and collection files for use with [Kometa](https://github.com/Kometa-Team/Kometa) on your Plex Media Server.

---

## Table of Contents

- [What KoManager Creates](#what-komanager-creates)
- [How It Works](#how-it-works)
- [Installation](#installation)
  - [Docker (Recommended)](#docker-recommended)
  - [Local (Linux)](#local-linux)
- [First Run & Settings File](#first-run--settings-file)
- [Settings Reference](#settings-reference)
  - [libraries](#libraries)
  - [status_overlay](#status_overlay)
  - [use_overlays](#use_overlays)
  - [movie_new_release](#movie_new_release)
  - [returning_soon_collection](#returning_soon_collection)
  - [in_history_collection](#in_history_collection)
  - [streaming_overlay](#streaming_overlay)
  - [top_10](#top_10)
- [Connecting KoManager YAMLs to Kometa](#connecting-komanager-yamls-to-kometa)
- [Scheduling](#scheduling)
- [Manual Run](#manual-run)
- [Advanced: Per-Status Overlay Overrides](Per-Status-Overlay-Overrides)

---

## What KoManager Creates

| Feature | Description |
|---|---|
| **Show Status Overlays** | Overlays for TV shows: Upcoming, New Series, New Airs MM/DD, Airing, Airs Today, Airing Next MM/DD, Ended, Canceled, Returning, Returns MM/DD |
| **Movie New Release Overlay** | A "NEW RELEASE" overlay for recently released movies, styled to match your show overlays |
| **Returning Soon Collection** | A Plex collection of shows returning within a configurable number of days |
| **In History Collection** | A Plex collection of library items released on this day/week/month in history |
| **Streaming Overlay** | An icon overlay showing which streaming service a show or movie is available on |
| **Top 10 Overlay & Collection** | Overlays and collections for shows/movies in a streaming service's Top 10 list |

KoManager updates date-based overlays (Airing Next, Returns MM/DD, etc.) daily so Kometa always has fresh dates.

---

## How It Works

1. On first run, KoManager creates a `settings.yml` file in your `/config` folder with all default values.
2. You edit `settings.yml` to match your Plex library names, paths, and preferences.
3. On the next run, KoManager generates YAML files at the locations you specified.
4. You point Kometa at those YAML files in your Kometa config. Kometa reads them and applies the overlays/collections.
5. KoManager runs daily (via schedule or cron) to keep date-based overlays current.

---

## Installation

### Docker (Recommended)

Image available on [Docker Hub](https://hub.docker.com/r/dweagle/komanager).

**Docker Compose:**

```yaml
services:
  komanager:
    image: dweagle/komanager:latest
    container_name: komanager
    user: 1000:1002
    environment:
      - TZ=America/New_York   # Your timezone
      - SCHEDULE=06:00        # Daily run time (24h format)
      - RUN_NOW=false         # Set to true to run once immediately on startup
    volumes:
      - /path/to/komanager/config:/config:rw
      # If overlay/collection save folders are outside /config, mount them too:
      - /path/to/kometa/overlays:/path/to/kometa/overlays:rw
    restart: unless-stopped
```

**Docker CLI:**

```bash
docker run -d \
  --name komanager \
  --user 1000:1002 \
  -e TZ=America/New_York \
  -e SCHEDULE=06:00 \
  -e RUN_NOW=false \
  -v /path/to/komanager/config:/config:rw \
  -v /path/to/kometa/overlays:/path/to/kometa/overlays:rw \
  --restart unless-stopped \
  dweagle/komanager:latest
```

> **Volume tip:** Any `*_save_folder` path you set in `settings.yml` must be mounted into the container. The path inside the container must match exactly what you put in the settings file.

---

### Local (Linux)

Requires Python 3.10+.

```bash
# 1. Clone the repo
git clone https://github.com/dweagle/komanager
cd komanager

# 2. Create and activate a virtual environment
python3 -m venv komanager-venv
source komanager-venv/bin/activate

# 3. Install dependencies
python3 -m pip install -r requirements.txt

# 4. First run — generates settings.yml in the current directory
python3 komanager.py -r

# 5. Edit settings.yml, then run again to generate your YAMLs
python3 komanager.py -r

# 6. Deactivate when done
deactivate
```

---

## First Run & Settings File

The first time KoManager runs it creates `settings.yml` (inside `/config` for Docker, or the working directory for local). It is pre-filled with sensible defaults that will produce overlays similar to the example images in the README.

**You must edit at minimum:**
- `libraries` — replace with your actual Plex library names and set the correct `library_type`
- `overlay_save_folder` — the path where Kometa will read your overlay YAMLs
- `font` — the path to the font file (a bundled `Inter-Medium.ttf` is used by default if left blank)

After editing, run KoManager again to generate the YAML files.

---

## Settings Reference

### `libraries`

Defines your Plex libraries. Each key is the exact Plex library name.

```yaml
libraries:
  TV Shows:
    library_type: show       # 'show' or 'movie'
    is_anime: False          # True disables TMDB with_original_language filter (for anime/non-English)
    use_watch_region: True   # False disables TMDB watch_region and monetization filters
  Movies:
    library_type: movie
    is_anime: False
    use_watch_region: True
```

---

### `status_overlay`

Global settings for all show status overlays. These apply to every status unless overridden per-status (see [Per-Status Overlay Overrides](Per-Status-Overlay-Overrides)).

```yaml
status_overlay:
  overlay_settings:
    days_ahead: 30                # Days ahead for Returns Next overlays (max 30)
    date_format: 1                # 1 = MM/DD, 2 = DD/MM, or custom e.g. "%B %-d"
    date_delimiter: "/"           # "/" "." "-" or "_"
    remove_leading_zero: False    # True = 1/2 instead of 01/02
    overlay_save_folder: /path/to/folder   # Where to write the overlay YAML files
    font: /path/to/font           # Font path for Kometa (leave blank to use bundled font)
    font_size: 45
    font_color: "#FFFFFF"
    horizontal_align: center      # left / center / right
    vertical_align: top           # top / center / bottom
    horizontal_offset: 0
    vertical_offset: 38
    use_backdrop: true            # false removes the colored rectangle behind the text
    back_width: 475
    back_height: 55
    back_radius: 30
    ignore_blank_results: "true"

    # TMDB Discover API settings (used to find air dates)
    with_status: 0
    watch_region: US
    with_original_language: en
    limit: 500
    with_watch_monetization_types: flatrate|free|ads|rent|buy
```

---

### `use_overlays`

Controls each individual status overlay. Nested under `status_overlay`.

Each status supports these base keys:

| Key | Description |
|---|---|
| `use` | `True` to create this overlay, `False` to skip it |
| `back_color` | Background color for this overlay (hex) |
| `text` | The overlay text label |
| `font_color` | Font color for this overlay (hex) |

**Available statuses:**

| Status key | What it shows |
|---|---|
| `upcoming_series` | Shows not yet released but planned/in production |
| `new_series` | Shows with their first episode in the last 21 days |
| `new_airing_next` | New shows airing an episode in the next 1–14 days |
| `airing_series` | Currently airing shows with a recent episode |
| `airing_today` | Shows airing an episode today |
| `airing_next` | Shows airing an episode in the next 1–N days (up to `days_ahead`) |
| `ended_series` | Shows with TMDB status "Ended" |
| `canceled_series` | Shows with TMDB status "Canceled" |
| `returning_series` | Returning/planned/in-production shows not caught by other overlays |
| `returns_next` | Returning shows with a new episode in the next 1–N days |

```yaml
  use_overlays:
    upcoming_series:
      use: True
      back_color: "#FC4E03"
      text: "U P C O M I N G"
      font_color: "#FFFFFF"

    airing_next:
      use: True
      back_color: "#003880"
      text: "A I R I N G "    # appends date automatically: A I R I N G  12/23
      font_color: "#FFFFFF"

    ended_series:
      use: True
      back_color: "#000000"
      text: "E N D E D"
      font_color: "#FFFFFF"
    # ... etc.
```

For per-status overrides of size, position, and backdrop image, see [Per-Status Overlay Overrides](Per-Status-Overlay-Overrides).

---

### `movie_new_release`

Creates a "NEW RELEASE" overlay on movies released within a set number of days.

```yaml
movie_new_release:
  use: true
  new_movie_save_folder: /path/to/folder   # Where to write the movie overlay YAML
  days_to_consider_new: 90                 # 1–90 days
  use_backdrop: true
  back_color: "#008001"
  text: "N E W  R E L E A S E"
  font_color: "#FFFFFF"
```

Positioning and font are inherited from `status_overlay > overlay_settings` unless overridden. See [Per-Status Overlay Overrides](Per-Status-Overlay-Overrides) for available per-movie override keys.

---

### `returning_soon_collection`

Creates a Plex collection of shows returning to air within a configurable window.

```yaml
returning_soon_collection:
  use: True
  collection_save_folder: /path/to/folder
  collection_days_ahead: 30      # Shows returning within this many days
  days_last_aired: 45            # Must have aired an episode within this many days
  use_poster: false              # true to specify a poster, false to use Kometa assets
  poster_source: url             # 'url' or 'file'
  poster_path: /path/to/poster
  visible_home: "true"
  visible_shared: "true"
  visible_library: "true"
  summary: "Shows returning soon!"
  minimum_items: 1
  delete_below_minimum: "true"
  sort_title: "!010_Returning"
```

---

### `in_history_collection`

Creates a Plex collection of items that were released on this day/week/month in history.

```yaml
in_history_collection:
  use: true
  in_history_save_folder: /path/to/folder
  in_history_range: weeks        # 'days', 'weeks', or 'months'
  starting_year: 1980
  ending_year: 2024
  use_poster: false
  poster_source: url
  poster_path: /path/to/poster
  visible_home: "false"
  visible_shared: "false"
  visible_library: "true"
  minimum_items: 1
  delete_below_minimum: "true"
  sort_title: "!012_In_History"
```

---

### `streaming_overlay`

Places a streaming service logo on posters for shows and movies. If no matching service is found, falls back to the Plex icon.

```yaml
streaming_overlay:
  use: true
  streaming_save_folder: /path/to/folder
  streaming_image_folder: config/path/to/streaming-images   # Kometa must have access
  streaming_image_size: default   # 'default' or 'small'
  logo_with_gradient: false
  logo_with_black_backing: false
  vertical_align: top
  horizontal_align: left
  vertical_offset: 35
  horizontal_offset: 30
  use_backdrop: true
  back_width: 215
  back_height: 70
  back_radius: 10
  back_color: "#000000D9"
  watch_region: US
  with_original_language: en
  with_watch_monetization_types: flatrate|free|ads|rent|buy
  use_vote_count: true
  vote_count: 2
  use_extra_streaming: true      # Enables streaming services not in Kometa's defaults
  streaming_services:
    default_streaming:
      Netflix: {use: true, limit: 1500, weight: 180}
      AppleTV: {use: true, limit: 1500, weight: 170}
      Disney: {use: true, limit: 1500, weight: 160}
      # ... etc.
    extra_streaming:
      AMC+: {use: true, limit: 1500, weight: 25}
      Starz: {use: true, limit: 1500, weight: 27}
      # ... etc.
  font: /path/to/font
```

`weight` controls which service icon wins when a show is available on multiple services. Higher weight = higher priority.

---

### `top_10`

Places a TOP 10 badge on posters and creates Top 10 collections using [Navino16's Flixpatrol Top 10](https://github.com/Navino16/flixpatrol-top10-on-trakt) Trakt lists.

```yaml
top_10:
  top_10_overlay:
    use: true
    overlay_save_folder: /path/to/folder
    vertical_align: top
    horizontal_align: left
    vertical_offset: 105
    horizontal_offset: 30
    font: /path/to/font
    font_size: 45
    font_color: "#80FF40"
    use_backdrop: true
    back_width: 215
    back_height: 70
    back_radius: 10
    back_color: "#000000B3"
  top_10_collection:
    use: true
    collection_save_folder: /path/to/folder
    visible_home: "false"
    visible_library: "true"
    visible_shared: "false"
    minimum_items: 1
    delete_below_minimum: "true"
    sort_title_prefix: "!020"
```

---

## Connecting KoManager YAMLs to Kometa

Once KoManager has generated your YAML files, add them to your Kometa `config.yml` under the appropriate library using [Kometa's file configuration](https://kometa.wiki/en/latest/config/files/#location-types-and-paths).

**Example Kometa config snippet:**

```yaml
libraries:
  TV Shows:
    overlay_files:
      - file: /path/to/kometa/overlays/overlay-status-tv-shows.yml
      - file: /path/to/kometa/overlays/overlay-streaming-tv-shows.yml
    collection_files:
      - file: /path/to/kometa/collections/collection-returning-soon-tv-shows.yml
      - file: /path/to/kometa/collections/collection-in-history-tv-shows.yml
  Movies:
    overlay_files:
      - file: /path/to/kometa/overlays/overlay-movie-new-release.yml
      - file: /path/to/kometa/overlays/overlay-streaming-movies.yml
```

KoManager names files based on library name, e.g.:
- `overlay-status-tv-shows.yml`
- `overlay-streaming-movies.yml`
- `overlay-movie-new-release.yml`
- `collection-returning-soon-tv-shows.yml`
- `collection-in-history-tv-shows.yml`

---

## Scheduling

### Docker

Set the `SCHEDULE` environment variable to a 24-hour time (e.g. `SCHEDULE=06:00`). The container will run KoManager at that time every day. Set it to run before your Kometa schedule.

To also run once immediately on container startup:
```
RUN_NOW=true
```

### Local (cron)

Add a cron job that runs before your Kometa schedule:

```bash
# Run KoManager at 5:45 AM daily
45 5 * * * cd /path/to/komanager && komanager-venv/bin/python3 komanager.py -r
```

---

## Manual Run

### Docker

Connect to the running container and run:

```bash
python3 komanager.py -r
# or
python3 komanager.py --run-now
```

### Local

```bash
source komanager-venv/bin/activate
python3 komanager.py -r
deactivate
```

---

## Advanced: Per-Status Overlay Overrides

Each individual status under `use_overlays` (and `movie_new_release`) supports optional keys to override the backdrop size, use a custom image as the backdrop, and independently position the image and text overlays.

See the **[Per-Status Overlay Overrides](Per-Status-Overlay-Overrides)** wiki page for full details.
