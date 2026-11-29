# HDHomeRun for Silo

Live TV from physical or emulated HDHomeRun HTTP endpoints in the ATTMonk Silo
fork. Built with Silo Plugin SDK v0.37.0 and the fork's `livetv/v1` contract.
Support belongs in this ATTMonk repository; upstream Silo does not support this
integration.

## Setup

1. Install the platform's `.silo-plugin.zip` on the ATTMonk Server. Its loopback
   stream relay is required for browser playback.
2. Open **HDHomeRun Devices**, add an endpoint and choose **Check Connection**.
   Use a tuner address such as `http://192.168.1.30`, or an emulator's HDHR base
   such as `https://your-dispatcharr/hdhr`. Path prefixes are supported.
3. Ensure Silo can reach discovery, lineup and advertised media addresses.
   Connection checks test only the staged endpoint; they reserve no tuner.
4. Choose No guide, SiliconDust guide, or XMLTV per endpoint. An XMLTV URL file
   is an alternative to entering the URL; configure only one.
5. Automatic capacity uses `TunerCount`, falling back to one. Set a lower limit
   when other applications share the tuner.

Endpoint addresses are explicit; subnet discovery and UDP-only devices are not
supported. Configuration is stored by Silo under global key `connection`.

## Refreshes and storage

Silo owns the refresh schedule: the default lineup interval is five minutes,
and administrator triggers take precedence. Configuration starts an initial
refresh. Overlapping callers wait for the same result; cancelling one caller's
wait leaves the shared refresh running. Device or guide failures are reported
while healthy endpoints and the last committed guide remain available.

XMLTV refreshes every six hours; SiliconDust refreshes every 20–28 hours with a
fresh discovery authorization value. Guide failures retry after 30 minutes.
SiliconDust's [guide documentation](https://info.hdhomerun.com/info/dvr:xmltv)
explains its subscription requirements.

Persist `/var/lib/continuum/plugins/<plugin_id>` using
[manifest.json](manifest.json), or set `HDHOMERUN_DATA_DIR`. The private
`guide.sqlite` database uses WAL and requires a local filesystem. Refreshes commit
metadata and guide rows together; health-only updates do not rewrite programmes.
Failed or unexpectedly empty guides retain the previous listings. Windowed guide
queries avoid loading the whole schedule. Legacy JSON/gzip caches are imported
once and kept for rollback. Device authorization is not persisted or returned.
XMLTV has a 256 MiB decoded cap and one million retained programmes; legacy
cache decoding is capped at 512 MiB.

## Stations and capacity

Endpoint IDs keep channels stable when devices are renamed or addresses change.
Equal device IDs, names or channel numbers never merge channels automatically.
Assign the same station key under **Channel names, guide matching, and failover**
to combine equivalent feeds. Lower priority wins; a busy/unavailable endpoint can
fail over before bytes are sent. Interrupted playback needs restarting.
Changing to a station identity requires reselecting old channel favorites.

Guide mappings use an explicit ID, then exact ID/number or an unambiguous name.
For emulator profiles sharing one tuner pool, use the same **Capacity group**
and **Shared tuner limit**. Per-endpoint limits still apply. Counters cover this
installation, so device busy responses remain authoritative for external use.

## Playback

Channel browsing, timeline guide, profile favorites/recent channels, multiview,
Picture in Picture and fullscreen share the Live TV player. MPEG-TS and nested
HLS assets stay behind Silo authentication. Tuner leases belong to the viewer,
renew while active, and expire after 90 seconds. Shared playback leases expire
after 75 seconds. The plugin stays running to preserve sessions and relays.

Compatible playback requires host FFmpeg and `/dev/dri/renderD128`. It converts
to H.264/AAC HLS up to 1080p/30 fps, sharing two GPU encoding slots with Dispatcharr
and Xtream. Decoding/scaling use the CPU; there is no software encoder fallback.
Optional Live Rewind defaults to 30 minutes, 5 GiB and a 2 GiB free-space reserve.
Each ingest reserves capacity. DRM channels cannot play; DVR is not provided.

Silo and the plugin must share a network namespace. Device-advertised hostnames
and their resolved aliases are allowed; additional media hosts require explicit
configuration. Redirects are checked. Reservations are not shared across nodes.
Optional calendar premiere shortcuts require the ATTMonk host extension; they
use expected metadata airtimes, not a confirmed regional broadcast schedule.

## Development and releases

Use the Go version in `go.mod` and Node 22+.

```sh
./scripts/verify-release.sh
./scripts/build-release.sh
go run ./cmd/dev -channels 120
```

The loopback-only dev harness uses emulated devices. Pass `-media-dir` with HLS
and `sample.ts` fixtures for video. Physical tuning, reception, protected feeds
and SiliconDust authorization require live hardware verification.

Builds target Linux amd64/arm64 and macOS arm64. A `feat`/`fix` push to `main`
automatically releases through `attmonk-ci` and updates the catalog. See
[third-party notices](THIRD_PARTY_NOTICES.md) and the
[initial verification record](docs/verification.md).
