# apparmor.d qbittorrent: SQLite resume storage cannot lock its database, and the RSS feed list cannot be saved

This repository reproduces two problems in [apparmor.d](https://github.com/roddhjav/apparmor.d)'s `qbittorrent` profile,
for a report on that project's issue tracker.

The profile grants qBittorrent's data folder [`rwl` without `k`][share].
With qBittorrent's SQLite resume data storage, every `fcntl` lock on `torrents.db` is denied;
SQLite turns the refused lock into [`SQLITE_BUSY`][sqlite], "database is locked",
and qBittorrent stops at startup with "An unrecoverable error occurred."

The configuration folder rule allows link targets only [directly inside `qBittorrent/`][config].
Saving `rss/feeds.json` links a temporary `rss/#<number>` file to the final name,
so that link is denied and the RSS feed list is never saved.

## Expected result

- ❌ The stock profile fails (red): both probes under `qbittorrent` fail, which reproduces the problems.
- ✅ The patched profile passes (green): the patch fixes both.

GitHub shows the stock job with a red cross and the other with a green check,
so a run whose overall status is "failure" is the expected outcome.

## Steps both jobs share

Both jobs build apparmor.d at commit [`b1512d3`][commit]
with its own [`just build`][jbuild] and [`prebuild`][jprebuild]
on Ubuntu 26.04, the only Ubuntu release `prebuild` [accepts][ubuntu],
install only `qbittorrent` with [`just local qbittorrent`][jlocal],
put it in enforce mode and check that it is.

Both add the same [harness lines](harness-local-qbittorrent) as `local/qbittorrent`,
so `sqlite3` and `python3` can run under the profile.
Each probe runs outside any profile first, as a control:

- `sqlite3 torrents.db 'PRAGMA journal_mode=WAL;' 'CREATE TABLE t(x);'` in `~/.local/share/qBittorrent`;
- a Python program that opens an unnamed `O_TMPFILE` file in `~/.config/qBittorrent/rss` and links it to `feeds.json`,
  the way Qt's atomic save does.

## ❌ Stock profile: fails (red)

The job `stock qbittorrent (a red run means the bug reproduced)` runs both probes under `qbittorrent`.
Its last two steps assert that they work,
so red runs on those steps mean the problems reproduced.

## ✅ Patched profile: passes (green)

The job `qbittorrent with the lock and link patch`
applies [`qbittorrent-sqlite-lock-and-rss-link.patch`](qbittorrent-sqlite-lock-and-rss-link.patch) first:
`rwlk` on the data folder, and link targets in the configuration folder's subfolders.

[share]: https://github.com/roddhjav/apparmor.d/blob/b1512d3f62af608e67144fc225c7e1eaa6597bc8/apparmor.d/profiles-m-r/qbittorrent#L62
[config]: https://github.com/roddhjav/apparmor.d/blob/b1512d3f62af608e67144fc225c7e1eaa6597bc8/apparmor.d/profiles-m-r/qbittorrent#L59
[sqlite]: https://github.com/sqlite/sqlite/blob/57520227c95396ce39ba6ecaac8d475b78dd3964/src/os_unix.c#L1024-L1038
[commit]: https://github.com/roddhjav/apparmor.d/commit/b1512d3f62af608e67144fc225c7e1eaa6597bc8
[jbuild]: https://github.com/roddhjav/apparmor.d/blob/b1512d3f62af608e67144fc225c7e1eaa6597bc8/Justfile#L88-L94
[jprebuild]: https://github.com/roddhjav/apparmor.d/blob/b1512d3f62af608e67144fc225c7e1eaa6597bc8/Justfile#L101-L104
[jlocal]: https://github.com/roddhjav/apparmor.d/blob/b1512d3f62af608e67144fc225c7e1eaa6597bc8/Justfile#L180-L203
[ubuntu]: https://github.com/roddhjav/apparmor.d/blob/b1512d3f62af608e67144fc225c7e1eaa6597bc8/cmd/prebuild/main.go#L34-L40
