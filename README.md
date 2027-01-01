# reel

A library manager for films, TV shows and sport, in the spirit of [beets](https://github.com/beetbox/beets).
`reel` identifies video files, files them into a directory tree that follows Plex's naming
conventions for [films](https://support.plex.tv/articles/naming-and-organizing-your-movie-media-files/)
and [TV shows](https://support.plex.tv/articles/naming-and-organizing-your-tv-show-files/), and keeps
a queryable SQLite database of what it has imported.

```
Movies/
  Blade Runner (1982) {tmdb-78}/
    Blade Runner (1982) {tmdb-78} {edition-Final Cut}.mkv
    Blade Runner (1982) {tmdb-78} {edition-Final Cut}.en.srt
TV Shows/
  Doctor Who (2005) {tvdb-78804}/
    Season 01/
      Doctor Who (2005) - s01e01 - Rose.mkv
```

## Quickstart

```sh
cargo install --path .  # or: nix profile install . (bundles ffprobe)
reel config --init      # writes ~/.config/reel/config.toml
```

Then edit the configuration:

```toml
[library]
database = "~/.local/share/reel/library.db"
movies = "~/Videos/Movies"
tv = "~/Videos/TV Shows"
sport = "~/Videos/Sport"  # leagues matched against TheSportsDB

[import]
operation = "copy"      # copy | move | hardlink | symlink | reflink | remux
subtitles = true        # bring sidecar subtitles along
probe = true            # record media information with ffprobe
strong_match = 0.08     # matches at or below this distance are applied unprompted
timid = false           # always ask, even about certain matches
videoconverter = "videoconverter"  # program used by the remux operation
remux_args = []         # extra videoconverter arguments, e.g. ["--anime"]
mux_subtitles = false   # have remuxes mux sidecar subtitles in

[naming]
id_tags = true          # {tmdb-123} / {tvdb-123} folder tags

[metadata]
tv_source = "tvdb"      # or "tmdb"
tmdb_api_key = ""       # v3 key or v4 read access token; or set TMDB_API_KEY
tvdb_api_key = ""       # v4 key; or set TVDB_API_KEY
thesportsdb_api_key = ""  # or set THESPORTSDB_API_KEY; empty uses the limited free key
tmdb_language = "en-US"
tvdb_language = "eng"
```

The `remux` operation needs [videoconverter](https://github.com/Sciencentistguy/videoconverter)
0.5 or later, or 0.6 with `mux_subtitles`; see [Remuxing](#remuxing).

Films are always matched against TMDB. Shows are matched against TVDB by default, or TMDB with
`tv_source = "tmdb"`. `ffprobe` (from ffmpeg) must be on `PATH` for media information.

API keys can also be kept in separate files with `tmdb_api_key_file`, `tvdb_api_key_file` and
`thesportsdb_api_key_file`.
A key is taken from the environment variable first, then the inline setting, then the file.

When a user has no configuration file, `/etc/reel/config.toml` is used if it exists.

### NixOS and home-manager

The flake provides `nixosModules.default` and `homeManagerModules.default`. Both install `reel`
(with `ffprobe`) and generate its configuration from `programs.reel.settings`, which takes the same
keys as `config.toml`. The home-manager module writes `~/.config/reel/config.toml`; the NixOS
module writes the system-wide `/etc/reel/config.toml`.

```nix
{
  imports = [ inputs.reel.homeManagerModules.default ]; # or nixosModules.default

  programs.reel = {
    enable = true;
    settings = {
      library = {
        movies = "/srv/media/Movies";
        tv = "/srv/media/TV Shows";
      };
      import.operation = "hardlink";
      metadata = {
        # The generated file is world-readable in the Nix store: point at secrets, don't inline them.
        tmdb_api_key_file = "/run/secrets/tmdb";
        tvdb_api_key_file = "/run/secrets/tvdb";
      };
    };
  };
}
```

## Command reference

| Command | Purpose |
| --- | --- |
| `reel import PATH...` | Identify files and file them into the library |
| `reel import --sport PATH...` | As `import`, matching against TheSportsDB's leagues and events |
| `reel rescan [PATH...]` | Add files already in the library folders but missing from the database |
| `reel list [QUERY]` | List items (`-f` for a template, `-p` for paths) |
| `reel info [QUERY]` | Show everything known about items, including streams |
| `reel move [QUERY]` | Rename files to match the current naming scheme |
| `reel sync [QUERY]` | Refresh titles and episode data from TMDB/TVDB/TheSportsDB, renaming files to match |
| `reel missing [QUERY]` | List aired episodes of shows with no file (`-s` includes specials) |
| `reel unmatched` | List video files in the library folders that are not in the database |
| `reel check [QUERY]` | List episode files whose length or own title doesn't fit the episode they are matched to |
| `reel update [QUERY]` | Re-probe changed files, drop entries whose files have gone |
| `reel remove QUERY` | Remove items from the library (`-d` also deletes the files) |
| `reel purge [QUERY]` | Remove items lacking a source, year, or episode numbering (`-d` also deletes the files) |
| `reel stats [QUERY]` | Summarise the library |
| `reel fields` | List fields usable in queries and templates |
| `reel config` | Show the effective configuration |

### Importing

`reel import` walks the given paths, guesses a title, year and episode numbering from each file
name (falling back to parent directories), and groups files by film or show. Each group is looked
up once. A confident match is applied automatically; otherwise you choose from the candidates,
search again, enter an ID (or paste a TMDB or TVDB page URL, or a TVDB slug), set the edition for every file in a film's
group (overriding any `{edition-…}` in the names), list the group's files, or skip. `--quiet` never prompts and skips
anything uncertain. `--timid` (or `timid = true`) asks even about certain matches and ID-tagged
names, so with `--quiet` it skips everything; `--no-timid` overrides the configuration. `--pretend` (or `--dry-run`) shows what would happen.
Everything imported is matched to TMDB or TVDB (or TheSportsDB, for sport); files that can't be matched are skipped.

An entered ID or URL is shown with its match percentage. A confident match is used straight
away, as with search results; otherwise, or in timid mode, you are asked to confirm it.

When a film is a single file and the match is uncertain, reel compares the file's running time
(from ffprobe, unless `probe = false`) with TMDB's for the best few candidates. That separates
remakes and films that share a name. A difference of up to 6% is ignored, which covers PAL speed-up
and credits. The penalty is lighter for files with an edition, which may legitimately run longer or
shorter. Running times are shown beside the candidates when you are asked to choose.

Shows are checked against their episode lists. A show is only chosen without asking, whether by
name, by an ID tag or by an entered ID, when its list has every file's episode; one that leaves any
file unmatched is offered as a candidate instead, so `--quiet` skips the group. When the match is
uncertain, or the best candidate lacks episodes, the best few candidates' lists are fetched and
each is ranked down for files whose episode it lacks: 2 points for any at all, plus half the share
unmatched, so a six-part miniseries cannot claim a hundred files from the long-running show it
shares a name with. Episode counts, and how many files are unmatched (`3 file(s) unmatched`), are
shown beside the candidates. If you choose a show anyway, files whose episodes it doesn't list are
skipped.

Each episode file's running time is also checked against the episode it is numbered as. Sources
round episode runtimes and often give nominal ones, so only a file shorter than two thirds or longer
than half again as long as its episodes (summed, for a multi-episode file) is rejected: a short
in a special's place, or two episodes filed as one. Such files are skipped with a warning and
show up in `reel unmatched`. Specials are often listed with a placeholder runtime, so `import`,
`rescan` and `sync` take `--skip-length-check` to place files whatever their length.

When you're there to answer, a file that can't be placed is asked about instead of skipped: give
the episode it really is (`s13e05`, `13x05`, `s2006e02`, or an air date such as `2006-02-05`), or
type words from its title or a year to search the show's episode list, which lists each match's
air date and runtime. A blank answer skips the file; Ctrl-C stops the import. This is how films in an anthology series, or
files numbered differently from the source, find their place. `reel sync` applies the same check to items already in the library,
leaving any that fail untouched and listing them.

A file still at the path an item was imported from, with the same size and modification time,
is skipped as already imported even when the library's copy differs (as a remux's does), so
importing a download folder again only picks up new files. A different file that has since taken
its place is imported as usual. Items imported before reel kept their source's size and
modification time are only recognised by the duplicate check.

#### Remuxing

`operation = "remux"` (or `--operation remux`) files each video as Matroska produced by
[videoconverter](https://github.com/Sciencentistguy/videoconverter), which keeps the first video
stream and the audio and subtitle streams in the languages it is told to keep, and turns raw PCM
audio into FLAC. reel always passes `--copy-video`, so video is never re-encoded. The source is
left where it is, as with `copy`, and sidecar subtitles are copied beside the new file.

With `mux_subtitles = true`, `.srt` and `.ass` sidecars are muxed into the new file instead, with
the language and the forced and SDH flags that their names give (`.en.forced.srt`). videoconverter
chooses among them by language just as it does the video's own subtitles, and any it leaves out,
including other formats and text that isn't UTF-8 or UTF-16, are still copied beside the file.
`subtitles = false` ignores sidecars either way.

Before asking anything, reel runs `videoconverter --version` and stops if the program is missing
or too old. Remuxes are queued until every group has been decided, so no prompt waits on
one, and then all handed to a single videoconverter, which runs them in parallel: one per CPU core
unless `remux_args` includes something like `["--parallel", "2"]`, which suits spinning disks or
network storage better. Each is written under a hidden `.….partial.mkv` name and renamed into
place when it succeeds, and only then recorded in the database, with media information probed from
the new file. A failed remux is reported and skipped without holding up the others; Ctrl-C stops
the remuxes still running and leaves those files unimported, as does Ctrl-C at a prompt
beforehand.

`remux_args` adds videoconverter arguments to every remux, and `--remux-arg` (repeatable) adds
more for one import, such as `reel import -o remux --remux-arg=--anime Frieren/`.
With the Nix modules, set `import.videoconverter` to the package's binary, e.g.
`"${pkgs.videoconverter}/bin/videoconverter"`.

When a file is the same film or episode (and edition and part) as one already in the library
but not a copy of it, an interactive import shows the files side by side: size, running time,
overall bitrate, codec, resolution and bit depth, HDR and Dolby Vision, colour, audio and
subtitle tracks, and title tag, with the rows on which they agree dimmed. Then you choose to
keep both, replace the library's file (`r`, or `r2` and so on when it has several), or skip the
new one. A replacement takes the library file's place only once it is complete, and the old
file and its sidecars are then deleted. An exact copy (the same size and resolution) is skipped
without asking, and `--quiet` keeps both. With the `remux` operation, the new file's tracks are
shown as remuxing will leave them, from `videoconverter --plan`, so you can decide before any
remuxing; its size and bitrate are still the source's.

`reel rescan` rebuilds missing database rows. It walks the library's film and TV folders (or the
paths given), identifies files the database doesn't know about exactly as `import` does, and
records them where they are. Nothing is moved or renamed; run `reel move` afterwards to bring the
names in line with the naming scheme. It accepts the same `--quiet`, `--timid`, `--no-timid`
and `--pretend` flags, and never removes rows (that's `reel update`).

`reel sync` refreshes items that were matched to TMDB, TVDB or TheSportsDB. It fetches each film or show once
from the source it was matched against (even if `tv_source` has changed since), updates titles,
years, episode titles and air dates, and prints what changed. Files are then renamed to match, as
`reel move` would; `--no-move` (`-M`) only updates the database, and `--pretend` shows what would
happen. Episodes that were "TBA" at import time are the usual beneficiaries. Fields the source
leaves blank keep their current values.

`reel missing` fetches the full episode list of every show among the matching items
and prints the episodes no file covers, grouped by show. Multi-episode files count for each
episode they span, and date-based files are matched by air date. Episodes with a future air
date are left out, as are specials (season 0) unless `--specials` (`-s`) is given.

`reel unmatched` is the other side: video files in the film and TV folders that the database has
no row for, usually ones an import or rescan couldn't match. They are grouped by the film or show
folder they sit in, labelled with what the library has there (or `nothing in the library`), with
loose files in a root listed separately. `reel rescan` tries to match them again.

`reel check` looks for episode files that aren't the episode they are matched to, without
changing anything, and lists them by show. It applies the import's length check against the
runtime the source now gives each episode, and it compares the titles a file gives itself, in its
container's title tag (`embedded_title`) and in its current and original file names, with the
source's episode titles. A file whose title clearly names another episode of the show is listed
with that episode, which catches two episodes swapped within a season, or a whole run numbered
one off, even when every file is the same length. Titles must be close (80% alike) and clearly
closer to the other episode than to the matched one, so `Part 1` and `Part 2` are never told apart
this way, and a file whose names and tag carry no episode title can only be length-checked.
Files numbered as episodes the source doesn't list, and files never probed, are counted rather
than checked; title tags are recorded when files are probed, so `reel update --force` fills them
in for items imported before reel kept them.

`reel purge` removes items whose metadata is incomplete: anything not matched to a source, films
without a year, and episodes without a season and episode number (or, for daily shows, an air
date). Missing episode titles don't count, since sources often fill them in later and `reel sync`
picks them up. It lists each item with what it lacks and asks first, like `reel remove`, and takes
the same `--delete` and `--yes` flags; a query narrows it to part of the library.

Handled along the way:

- Plex `{tmdb-…}`/`{tvdb-…}` tags already present in names are used for a direct lookup.
- Editions (`{edition-Director's Cut}`) and split films (`- pt1`).
- Multiple versions of the same film or episode, when you keep both, gain a resolution suffix (`- 1080p`). The copy
  already in the library is renamed the next time `reel move` runs. Copies that would share a
  name get a `copy 2`, `copy 3`, … suffix after the resolution.
- Multi-episode files (`s02e01-e03`), specials (`Season 00`) and date-based shows.
- Sidecar subtitles are renamed with their video, keeping suffixes such as `.en.forced.srt`.
- Samples and Plex extras folders (`Featurettes`, `Trailers`, …) are ignored.

#### Sport

`reel import --sport` (`-s`) matches files against [TheSportsDB](https://www.thesportsdb.com)
instead of TMDB and TVDB. A league stands in for a show, each of its seasons for a season (numbered
by the year it starts in, so `2023-2024` is `Season 2023`), and each event for a date-based episode.
Files are filed in the `sport` folder rather than the TV one, since Plex's TV agents can't match
leagues: give that folder a Plex library of its own using the Personal Media Shows agent.

```
Sport/
  English Premier League {thesportsdb-4328}/
    Season 2023/
      English Premier League - 2024-03-02 - Arsenal vs Spurs.mkv
```

Names are read as for date-based shows, so `Formula 1 2024-03-02 Bahrain Grand Prix.mkv` (the form
TheSportsDB itself gives events) is the league, the event's date and its name. When several events
took place that day, as a day of a football league's fixtures did, the words after the date pick the
one whose name they clearly match (`Arsenal v Spurs` finds `Arsenal vs Spurs`); a file that doesn't
say which is asked about or skipped, as is one whose name gives no date at all, once its league is
matched: the date you give fetches that season's events. A link to the event's page on
TheSportsDB (`https://www.thesportsdb.com/event/2408215-…`) gives its date and name in one go, and given when asked for a league's ID, it enters the event's
league. Dates are TheSportsDB's, which are UTC, so a recording of a
late kick-off may need the next day's date. `reel rescan` scans the sport folder this way too, and
`reel rescan --sport PATH` does for other folders. `sync`, `missing`, `check` and `unmatched` treat
leagues as they do shows. Events carry no running time, so files are never rejected for their length.

TheSportsDB's v1 API has no league search, so reel fetches its list of leagues and compares names;
a league can also be entered by ID or by its page URL (`https://www.thesportsdb.com/league/4370`).
Without `thesportsdb_api_key` reel uses the free key, which TheSportsDB limits to about 30
requests before a two-minute wait, and to the first few results of each: ten leagues, five seasons
and fifteen events of a season. So with the free key few leagues can be found by name: enter the
league by its ID, or by the page URL of the league or any of its events. A season cut short is
listed round by round from where its list stops, as the free key gives rounds in full: a request
per round, fetched once per season each run, so a long season may wait out the rate limit.
Events outside any round, such as pre-season testing, are missed beyond the season's first
fifteen. A [premium key](https://www.thesportsdb.com/pricing) has none of these limits.

### Queries

Queries follow beets: bare words match film, show and episode titles; `field:value` matches a
field; terms are ANDed; `^` negates a term.

```sh
reel ls kind:movie year:1990..1999
reel ls hdr:dv dv_profile:fel            # Dolby Vision profile 7 FEL
reel ls hdr:hdr10+ ^atmos:true           # HDR10+ without any Atmos track
reel ls audio_codec:truehd audio_channels:8
reel ls subtitle_language:eng subtitle_forced:true
reel ls -f '$title ($year) $resolution $hdr $audio_codec' doctor season:1
```

Text fields match substrings, or exactly with `field:=value`. Numeric fields accept `n`, `a..b`,
`a..` and `..b`. `hdr` matches one format out of the stored list (`DV`, `HDR10+`, `HDR10`, `HLG`,
or `SDR`). Audio and subtitle fields match if any stream of the file matches.

### Media information

Recorded per file: resolution, video codec, bit depth, colour space, primaries, transfer function,
HDR formats and Dolby Vision profile (`5`, `8.1`, `8.4`, `7 FEL`, `7 MEL`, …). Recorded per audio
stream: title, language, codec and profile, channel count and layout, and Dolby Atmos presence.
Recorded per embedded subtitle stream: title, language, codec, and forced/SDH flags.

HDR10+ and the profile 7 enhancement-layer type are read from the first video frame's metadata.
The FEL/MEL distinction is a heuristic on the RPU's non-linear quantisation parameters.

## Design

| Module | Role |
| --- | --- |
| `parse` | File name → title, year, episode numbering, edition, part |
| `metadata` | `MovieSource`/`ShowSource` traits, TMDB, TVDB and TheSportsDB clients, candidate scoring |
| `import` | Discovery, grouping, match decisions, and the per-file import step |
| `naming` | Plex-convention paths, sidecar subtitle discovery |
| `fileops`, `remux` | Placing files: copy, move, links, and remuxing with videoconverter |
| `versions` | Comparing a new file with the library's versions and asking which to keep |
| `probe` | ffprobe invocation and interpretation |
| `library`, `query` | SQLite storage and query compilation |
| `commands` | list, info, move, update, remove, purge, stats |
| `sync` | Refreshing identified items from their metadata source |
| `missing` | Listing episodes of shows that have no file |
| `unmatched` | Listing library files that are not in the database |
| `check` | Listing episode files whose length or title contradicts their match |

## Potential future work

- Fetching sidecar subtitles from OpenSubtitles.
- Plex local extras (trailers, featurettes) rather than ignoring them.
