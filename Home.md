# Curator

<img alt="Curator screenshot" src="https://github.com/user-attachments/assets/c407fc72-de25-4e5c-8a36-16922e34957d" />
<img alt="Curator screenshot" src="https://github.com/user-attachments/assets/6912f40a-7ac4-4834-b5b0-d43a9d2b53ca" />
<img alt="Curator screenshot" src="https://github.com/user-attachments/assets/f96319d1-5574-4df4-91c5-7e660b4cff95" />

Curator is a media manager built for Kodi. It covers the path from a finished download in Radarr, Sonarr or Lidarr to
a Kodi library update: it indexes music, movies, movie sets and TV shows, reads and writes Kodi `.nfo` files and
artwork, probes every video for codec, HDR and audio details, and asks the player to scan the folder that changed.
It also works with Jellyfin, Emby, Plex and Navidrome. It runs in Docker and is used from a web browser.

This page is a guide with examples. The [README](https://github.com/jonnypuma/curator#readme) describes every feature
in full, and the [changelog](https://github.com/jonnypuma/curator/blob/main/changelog.md) lists what changed.

**Contents**

- [Install](#install)
- [First run](#first-run)
- [Library folders](#library-folders)
- [Scanning](#scanning)
- [Scraping, artwork and ratings](#scraping-artwork-and-ratings)
- [Renaming](#renaming)
- [How file names are read](#how-file-names-are-read)
- [Radarr, Sonarr, Lidarr and Bazarr](#radarr-sonarr-lidarr-and-bazarr)
- [Kodi and other players](#kodi-and-other-players)
- [Tags, saved filters and smart playlists](#tags-saved-filters-and-smart-playlists)
- [Subtitles](#subtitles)
- [Video tools](#video-tools)
- [Duplicates and cleaning up](#duplicates-and-cleaning-up)
- [Keeping an eye on the library](#keeping-an-eye-on-the-library)
- [Safety and backups](#safety-and-backups)
- [Troubleshooting](#troubleshooting)

---

## Install

You need Docker with Compose. The stack is two containers: Curator and PostgreSQL. Get the source with git, or
download `curator-<version>.zip` from [Releases](https://github.com/jonnypuma/curator/releases) and unpack it.

```sh
git clone https://github.com/jonnypuma/curator.git
cd curator
cp docker-compose.yml.example docker-compose.yml
cp .env.example .env
```

Edit `.env`. These are the lines to set first:

```ini
# Host folders. They must already exist.
MUSIC_PATH=/mnt/media/Music
MOVIES_PATH=/mnt/media/Movies
TV_PATH=/mnt/media/TV

# Set these three for your own system.
TZ=Europe/London
# The user and group that own your media.
PUID=1000
PGID=1000

# Needed for Radarr, Sonarr, Lidarr and Bazarr webhooks. Use a long random text.
CMM_API_KEY=

# Optional login for the web page, as user:password.
BASIC_AUTH=

# Change the database password before the first start.
POSTGRES_PASSWORD=choose-your-own
```

Then start it:

```sh
docker compose up -d
```

Open `http://<host>:4455`.

### Updating

Get the new source (`git pull`, or the new release zip), then build the image again:

```sh
docker compose up -d --build curator
```

All of Curator's code is inside the image, so an update does nothing until the image is rebuilt.

### More library folders

Mount each extra folder as another path in `docker-compose.yml`, then add the container path in Curator:

```yaml
    volumes:
      - ${MOVIES_PATH:-/your/movies/share}:/movies
      - /mnt/media/4K Movies:/movies-4k
      - /mnt/flac:/music-flac
      - /mnt/media/Music Videos:/musicvideos
```

The example compose file has no music videos volume. To use that tab, mount a folder as above, then add
`/musicvideos` under Settings, General with the media type **Music videos**.

### What to back up

| Folder or volume | What it holds | Back up? |
|---|---|---|
| `config` | settings, logs, Trakt tokens, undo files | Yes |
| `data` | artwork you uploaded or replaced, added logos | Yes, it cannot be rebuilt |
| `curator-pg` (volume) | the PostgreSQL database | Yes, through Settings, Backup |
| `backups` | database dumps | Keep a copy elsewhere |
| `cache` | thumbnails, downloaded artwork, preview videos | No, it fills again |

## First run

The setup wizard opens by itself on a new install. **Settings, About, Run setup wizard** opens it again.

1. **Library folders:** add music, movies, TV and music video folders. Each is checked at once.
2. **Metadata and artwork:** keys for TMDB, TheTVDB, OMDb, fanart.tv, Last.fm and AcoustID, each with a **Test** button.
3. **Download apps:** Radarr, Sonarr, Lidarr and Bazarr, the webhook address and path mappings.
4. **Players:** Kodi, Plex, Emby, Jellyfin and Navidrome, with Curator path to player path rows.
5. **Finish:** what is set up, and which library to scan first.

Every step can be skipped and changed later in Settings. A TMDB key is enough to start with movies and TV.

## Library folders

Each library folder has one media type: Music, Movies, TV shows or Music videos. A folder cannot sit inside a folder
of another type.

An example layout that Curator and Kodi both read:

```
/movies
  Apocalypse.Now.1979.Final.Cut/
    Apocalypse.Now.1979.Final.Cut.UHD.Bluray.2160p.TrueHD.Atmos.7.1.DV.HDR10.HEVC.mkv
    ...same name.nfo
    poster.jpg  fanart.jpg  clearlogo.png
    ...same name-trailer.mkv
    Extras/
/tv
  Severance/
    tvshow.nfo  poster.jpg  season01-poster.jpg
    Season 1/
      season.nfo
      Severance.S01E03.In.Perpetuity.1080p.AVC.mkv
      Severance.S01E03.In.Perpetuity.1080p.AVC.nfo
    Specials/
/music
  <album artist>/
    [<year>] <album>/
      Disc 1 - 01 - <title>.flac
      album.nfo  discart.png
```

### Names that carry the details

Curator reads the title, year, edition and ids from a folder or file name:

| Name | Title and year | Also read |
|---|---|---|
| `Heat (1995) [tmdbid-949]` | Heat, 1995 | TMDB id 949 |
| `Dark (2017) {tvdb-334824}` | Dark, 2017 | TVDB id 334824 |
| `Alien (1979) {edition-Director's Cut} [imdbid-tt0078748]` | Alien, 1979 | Director's Cut, IMDb id |
| `Alien.1979.Directors.Cut.2160p.UHD.BluRay.REMUX.mkv` | Alien, 1979 | Director's Cut |
| `Movie.2001.Extended.1080p.mkv` | Movie, 2001 | Extended Cut |

If a name carries two editions, only one is kept.

Music on several discs can use a folder per disc (`CD1`, `Disc 2`, `Digital Media 01`, `Vinyl 01`); they are read as
one album:

```
The Kooks/
  Konk (Deluxe)/
    Digital Media 01/
    Digital Media 02/
```

A music video is named `Artist - Title (Year).ext`, or described by a Kodi `<musicvideo>` `.nfo` beside it.

## Scanning

The **Scan** button follows the library that is open. Movie and TV scans have three modes:

| Mode | What it does | Use it when |
|---|---|---|
| Incremental deep scan | Reads only new and changed files | Day to day |
| Full | Walks every file, probes what is new, changed or failed, looks up what is missing | Something is missing |
| Deep | Probes every file and looks every item up again | After a large change |

An empty library offers Deep only. Scan schedules are on **Settings, Sync**.

Useful settings on the Movies and TV tabs, under **During a scan**: download missing metadata and artwork, download
trailers, download missing subtitles, and update the players with what changed.

## Scraping, artwork and ratings

Press **Scrape** in a list, or right-click selected items.

- Sources are asked in parallel. For each field, the first source in your order wins.
- **Overwrite metadata** and **Overwrite artwork** are separate. Off fills only empty values.
- The **padlock** keeps an item as it is. An edited field is locked on its own.
- **Fix Match** searches again or takes a pasted id. **Undo Fix Match** is offered for seven days.
- **Default rating** picks the score shown and written to the `.nfo`. **Update ratings** refreshes scores only.

Example, editing provider ids by hand: open Edit and write `tmdb=1022, tvdb=2405` in **Provider ids**.

**Movie sets:** choose a central set folder, for example `/movies/_Sets`, and point Kodi's "Movie set information
folder" at the same place. A set page also lists the movies you do not have, with **Search in Radarr**.

**Clean artwork** swaps fanart that carries a title or logo for clean pictures. Pictures you picked yourself and
locked items are left alone.

## Renaming

Right-click a movie, show, season or episode and choose **Rename files**. Every move is shown first. Sidecar files
(`.nfo`, artwork, subtitles) follow their video, and a failed move puts back the moves already made.

Patterns are Jinja2 and are set under **Settings, Files**. The **Syntax builder** under each box writes them for you.

The defaults for TV are:

```jinja
# Show folder
{{ show.title | dot }}{% if show.year %}.{{ show.year }}{% endif %}{% if show.id.tvdb %}.tvdbid-{{ show.id.tvdb }}{% endif %}

# Season folder
{% if episode.season_raw == 0 %}Specials{% else %}Season {{ episode.season_raw }}{% endif %}
```

A shorter movie folder pattern of your own could be:

```jinja
{{ movie.title | sanitize }} ({{ movie.year }}){% if movie.id.tmdb %} [tmdbid-{{ movie.id.tmdb }}]{% endif %}
```

`dot` joins words with dots. `sanitize` removes characters a file system does not accept. `pad(2)` writes `3` as `03`.

Music uses its own tokens. The default folder and file patterns are:

```
%albumartist%/[%year%] %album%$if(%multidisc%,/CD%discnumber%)
Disc %discnumber% - $num(%tracknumber%,2) - %title%
```

If Radarr or Sonarr manage a title, move it between folders in those apps, not with Curator's **Move to**.

## How file names are read

Codecs are read from the file itself. The name supplies the source, edition and release group.

| In the name | Read as |
|---|---|
| `S01E02E03` | Season 1, episodes 2 and 3 |
| `S01E01-E04` or `1x01-1x04` | Episodes 1 to 4 |
| `Dark - 1x05 - Truths.mkv` | Season 1, episode 5, titled Truths |
| `E02` or `02 - Title` inside a season folder | Episode 2 of that season |
| `Dark 2017-12-01.mkv` | Not recognised: no numbering by date |
| `Dark - 05.mkv` outside a season folder | Not recognised: no season |
| `2160` without `p` | 4K |
| `WEB` on its own | WEB-DL |
| `Criterion` | The Criterion edition |
| `cd1`, `part2` | Parts of one movie |
| a name ending `-trailer` | A trailer, never a movie |
| a name ending `-featurette`, `-behindthescenes`, `-deleted` or `-interview` | An extra |
| `Movie trailer.mkv` | Not an extra by name: only the hyphen form counts |
| `Movie.en.forced.srt` | English forced subtitle for `Movie` |

A new film shorter than 10 minutes or episode shorter than 1 minute is left out. **Tools, Left out files** lists them,
and **Add anyway** lets one in. With Sonarr set up, Sonarr's season and episode numbers win over the file name.

## Radarr, Sonarr, Lidarr and Bazarr

Set `CMM_API_KEY` in `.env` and run `docker compose up -d`. Until it is set, webhooks answer 503; a wrong key answers
401. The address is below (the key can also be sent in an `X-Curator-Key` header):

```
http://<host>:4455/api/v1/webhooks/arr?apikey=<CMM_API_KEY>
```

| App | Where | What to tick or enter |
|---|---|---|
| Radarr, Sonarr | Settings, Connect, Webhook | On Import, On Upgrade, On Rename and the delete events |
| Lidarr | Settings, Connect, Webhook | The same address, including the delete events |
| Bazarr | Settings, Notifications | Apprise URL `json://<host>:4455/api/v1/webhooks/arr?apikey=<CMM_API_KEY>` |

What happens after an import:

1. The event waits in a queue. Each new event restarts a 20 minute timer, never longer than 120 minutes in all
   (`CMM_DEBOUNCE_MINUTES`, `CMM_MAX_POSTPONE_MINUTES`).
2. Curator scans only the affected folders and scrapes new items.
3. File jobs run, such as subtitle clean-up and trailers.
4. The players are told to update.

**Tools, Follow imports** shows each import as a row of steps, with the reason when one fails.

**Different paths:** if an app sees `/data/movies` where Curator sees `/movies`, add a row under
**Settings, General, Remote path mappings**.

## Kodi and other players

Set each player under **Settings, Integrations** and press **Test**.

### Kodi path mappings

Kodi scans folders, so Curator has to give it the folder in Kodi's own path text. Find that text in Kodi's
`userdata/sources.xml`:

| System | File |
|---|---|
| Windows | `%APPDATA%\Kodi\userdata\sources.xml` |
| Linux | `~/.kodi/userdata/sources.xml` |
| LibreELEC, CoreELEC | `/storage/.kodi/userdata/sources.xml` |
| Android | `Android/data/org.xbmc.kodi/files/.kodi/userdata/sources.xml` |

Copy the `<path>` text, not the `<name>`. Example: Curator mounts a share at `/media` and Kodi uses
`nfs://192.168.1.20/Media/Movies/` and `nfs://192.168.1.20/Media/TV/`. One row covers both:

| Curator path | Kodi path |
|---|---|
| `/media` | `nfs://192.168.1.20/Media` |

If a changed folder matches no row, Kodi scans the whole video library instead. The Queue row then says **Full scan**
and why. This is the usual cause of slow Kodi updates.

### Updating the players by hand

**Update player library** in the right-click menu tells the players you pick to read the item again. **Rescan in
Sonarr**, **Radarr** or **Lidarr** only asks that app. An update a player could not take is kept in the Queue under
**Failed** and retried when the player answers again.

### Watched state

**Player watched sync** copies play counts, last played times and resume points between Curator and Kodi, Jellyfin,
Emby and Plex. The higher count and later time win. Nothing is marked unwatched unless **Spread unwatching** is on.

**Trakt** signs in with a device code. Create an application at <https://trakt.tv/oauth/applications>, paste its
client ID under **Settings, Sync, Trakt**, press **Connect with Trakt** and enter the code at
<https://trakt.tv/activate>.

## Tags, saved filters and smart playlists

Click a quality badge in a table to filter by it. Badges in different columns combine, for example 4K with Atmos.

**Example: a "4K Dolby Vision" playlist in Kodi**

1. In Movies, click the **4K** badge, then the **P7** badge.
2. Press **Save filter**, give it a name, and tick **Kodi smart playlist**.
3. Curator writes `Curator - <name>.xsp` to `config/playlists/video` (the folder is set under Settings, Files).
4. Point Kodi's `userdata/playlists/video` at that folder, or copy the file there.

The playlist lists the file names that match, so Kodi needs no tags.

The playlist is rewritten after every scan.

A saved filter can also add a **tag** to everything it matches, or run an action every day or week: scrape what is
missing, quick integrity check, or download trailers. **Tags** in the toolbar renames, merges and deletes tags.

## Subtitles

- **Find subtitles** (right-click) searches OpenSubtitles.com. A **File match** was made for that exact file.
  Searching needs an API key; downloading also needs your login.
- **Sync** opens the video beside the subtitle lines. One marked line shifts everything; two or more also fix a frame
  rate difference. **Sync automatically** uses alass (x86-64 only).
- Picture subtitles (VobSub, PGS) are read with OCR and can be exported as `.srt`.
- **Normalize subtitles** makes them UTF-8 and names them `<video>.<language>[.forced][.default][.sdh].<ext>`.

The previous subtitle is kept as `.sync-backup`.

## Video tools

These work on `.mkv` files:

- **Default** and **Language** buttons set the track a player starts with.
- **Convert to DV 8.1** turns Dolby Vision Profile 7 into 8.1 as a new `.p8.mkv` file. The original stays unless
  you ask for it to be removed.
- **Tracks** rewrites the file with only the tracks you keep.
- **Split episodes** (experimental) cuts a multi-episode file without re-encoding. Check every cut. **Restore
  original** undoes it.
- **Check integrity** decodes the start and end of a file; **Full integrity check** decodes all of it.

## Duplicates and cleaning up

- The same release twice gets a **Duplicate** pill. A lower copy gets **Upgrade available**.
- **Bulk duplicate cleanup** shows a preview of what stays and goes before anything is deleted.
- **Library analytics** has disk space, an orphan report comparing the library with Radarr, Sonarr and Lidarr, an
  upgrade wishlist and the activity history.

## Keeping an eye on the library

- **Health score:** each movie and show gets 0 to 100. By default it counts matched, scraped, `.nfo`, poster, fanart
  and a file that probes cleanly; subtitles and other file warnings can be added in Settings. Filter on **Needs work**.
- **Tools, What changed:** what was added, deleted, renamed or replaced, and which jobs failed.
- **Tools, Left out files:** files too short to be added, with **Add anyway**.

## Safety and backups

- **Recycle bin:** Delete from disk moves files to `.curator-trash` in the library folder, for 30 days by default.
- **Offline folders:** a library whose mount has gone away is skipped and nothing is removed.
- **Prune limit:** one scan will not drop more than 20% of a folder or mount.
- **Removing a library's items:** take the path out under Settings, General, then scan. No video file is deleted.
- **Backups:** Settings, Backup. A snapshot before large changes can be switched on.
- **Notifications:** Discord, Slack, Telegram, Pushover, ntfy, Gotify, Apprise or a webhook.

## Troubleshooting

| Problem | What to check |
|---|---|
| A library shows **offline** | The mount or share is not connected on the host |
| A library shows **unreadable** | Permissions for `PUID` and `PGID` |
| A library shows **empty** | The mount came back empty, or the folder really is empty |
| Kodi cannot read new files | Run `find <library> -type d -exec chmod 775 {} +` and `find <library> -type f -exec chmod 664 {} +` once |
| `.nfo` files and artwork are not written | The volume is mounted read-only |
| Webhooks answer 503 | `CMM_API_KEY` is not set |
| Webhooks answer 401 | The key on the webhook address is wrong |
| Nothing changed after an update | Rebuild: `docker compose up -d --build curator` |
| The container will not start, or a library is empty | A folder in `.env` does not exist on the host |
| Kodi answers "Internal error" | Kodi cannot reach its own database; `kodi.log` has the reason |
| A short film was not added | **Tools, Left out files**, **Add anyway**, or lower the length under Settings, Files |
| Kodi scans everything after one import | A path mapping row is missing |
| Items stay after files are gone | The 20% limit; run a full scan, or filter **Not found** and remove |
| Trailer downloads fail | Open About and press **Update yt-dlp** |
| No Automatic subtitle sync button | alass is only built for x86-64 |
| Scans are slow | Adjust `CMM_PROBE_WORKERS` (1 to 20, default 8) |

The log windows in the app, and **Slow requests** under About, show what Curator was doing. The API is documented at
`http://<host>:4455/api/v1/docs`.
