# Provenance: Kentucky 2026 Regular Session

This repo is the archive of one finished legislative session: **Kentucky 2026 Regular Session**
(OpenStates session id `2026RS`, 2026-01-06 to 2026-04-15). It holds only that session's folder:

    country:us/state:ky/sessions/2026RS/

| | |
|---|---|
| Bills | 1,737 |
| Files | 9,017 |
| Bills with roll-call votes | 421 |
| OpenStates' count when copied | 1,737 (API 2026-11-28) |
| Copied from | [`govbot-history/ky-legislation-data`](https://github.com/govbot-history/ky-legislation-data) (until 2026-11-27: `govbot-data/ky-legislation`) |
| Source commit | [`5d970063e60de83b183cad76cbeec4058b44c616`](https://github.com/govbot-history/ky-legislation-data/tree/5d970063e60de83b183cad76cbeec4058b44c616) (2026-11-25T02:04:59-06:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/ky-legislation-scraper`](https://github.com/govbot-history/ky-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/ky-legislation-data.git src
    git -C src checkout 5d970063e60de83b183cad76cbeec4058b44c616
    diff -r src/country:us/state:ky/sessions/2026RS country:us/state:ky/sessions/2026RS   # no output: identical

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
