> [!IMPORTANT]
> Plex cannot read metadata from MKV files. Recastr saves files as MP4 by default so leave those settings alone.

There is no explicit media center integration. Instead, Recastr formats file paths and writes metadata in a way that Plex, Jellyfin, and Kodi pick up automatically.

## Setup

- Make sure Recastr's download directory is visible to your media center app.
- Create a new Media Profile with the **Media Center** preset.
  - You can tweak the parent directory in `Output path template` if needed, but don't change anything else about the template.
- Point your media center app at the directory the template writes to, as a **TV shows** library.
  - In Plex you likely want a new library just for YouTube (Settings > Manage > Libraries > Add Library). Enable `Prefer local metadata` and `Use local assets` in the library's Advanced settings.
- Keep YouTube content in a separate directory from your normal TV shows.

## NFO files and artwork

When **Create NFO data** or **Download Series Images** is enabled, Recastr needs each source's root folder so it can place `tvshow.nfo` and artwork (poster, fanart, banner) there. By default it finds it by looking for a season-style folder in your template (eg: `Season 1` or `s2024`) and using its parent.

If your template doesn't use season folders - like YouTube-style `Videos` / `Shorts` folders or a flat layout - attach `{{ series_root }}` to the folder that should act as the root:

- `/{{ source_custom_name }}{{ series_root }}/Videos/{{ title }}.{{ ext }}` - artwork is stored in `/{{ source_custom_name }}`
- `/{{ source_custom_name }}{{ series_root }}/{{ title }}.{{ ext }}` - flat layout; artwork is stored alongside the media files

The marker expands to nothing in the final path - it only tells Recastr where the root is. It must be attached to a directory name (not the filename or on its own) and can only appear once.

**Note:** make sure the marked folder is unique per source (eg: it contains `{{ source_custom_name }}`). If two sources resolve to the same root folder, they overwrite each other's NFO and artwork.

After changing a template on a profile that already has downloads, use **Tools → Reconcile** to move existing files to the new layout without re-downloading.
