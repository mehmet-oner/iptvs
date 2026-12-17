# Turkish and international TV playlist

In IPTV Smarters on Google TV, choose **Add M3U Playlist** and use:

**https://mehmet-oner.github.io/iptvs/playlist.m3u8**

This repository publishes one UTF-8 extended M3U playlist, with Turkish channels
and selected US, UK and Dutch services. `sources.json` is the editable input;
`build_playlist.py` creates `playlist.m3u8` and `validation-report.json`.

## Rebuild

Use Python 3.10+ with the pinned dependencies (YouTube extraction and FFmpeg):

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python build_playlist.py
.venv/bin/python -m unittest -v
```

A separate FFmpeg binary can be supplied with `--ffmpeg /path/to/ffmpeg`.
The September 17 rebuild used FFmpeg 7.1 from the task-local
`imageio-ffmpeg` 0.6.0 package. That binary is not committed to Git.

```sh
python3 build_playlist.py --workers 8 --timeout 12 --retries 1 --decode-seconds 4
```

The default **decode** mode requires FFmpeg; it never silently falls back to a
weaker check. For diagnostic HTTP checks only, use `--validation reachability`.
That mode reports `reachability_only`, not `video_decoded`, and can include
responses that have not been proved playable. Do not use it for a verified release.

GitHub Pages publishes the root of `main`. Rebuild and push to refresh the URL.
A Codex automation gathers sources and runs a full validated rebuild from this
local checkout. If publication guards fail, it can renew only Sözcü while
preserving other channels and their validation dates. This computer and Codex must be available; sleep, network
failures or YouTube changes can prevent refreshes. A playback session that
keeps an old signed URL for six hours may need the channel reopened. Signed URLs expire after
roughly six hours. The refresh is not hosted by GitHub Pages.

To refresh only Sözcü manually:

```sh
.venv/bin/python refresh_sozcu.py
```

`streams/sozcu-1080.m3u8` and `streams/sozcu-720.m3u8` are HLS masters with
separate AAC audio and H.264 video. They are staged on loopback HTTP for actual
decoding before publication. The two playlist entries are quality alternatives
from the same official YouTube broadcast, not independent providers. Refresh
failures leave existing files unchanged. The report preserves the full-build
evidence date and adds a separate Sözcü refresh date.

## Source research — September 17, 2026

The selection favors broadcaster entry points, then maintained catalogs and
validated alternatives. Repository activity and scheduled checks help discover
fresh URLs; neither proves that every channel works.

| Source | Evidence checked | How it is used |
| --- | --- | --- |
| Broadcaster live pages/CDNs | Player URLs from Number1, Kanal D, Show TV, Star, NTV, TV8, Halk TV, Habertürk, CBS, Sky and Bloomberg | Preferred direct entry points, tested again on every rebuild |
| [iptv-org](https://github.com/iptv-org/iptv) | Country playlists dated September 17; [update workflow](https://github.com/iptv-org/iptv/blob/master/.github/workflows/update.yml) schedules daily updates | Broad Turkish discovery; explicit international channel allowlists |
| [Free-TV](https://github.com/Free-TV/IPTV) | Active September 17; [fast checks](https://github.com/Free-TV/IPTV/blob/master/.github/workflows/check_channels_fast.yml) every six hours and [deep checks](https://github.com/Free-TV/IPTV/blob/master/.github/workflows/check_channels_deep.yml) every two days | Selected country lists with additional exclusions and our own decoding |
| [discevisita](https://github.com/discevisita/iptv) | Additional maintained Turkish/Cyprus playlist | Additional candidates with corrected channel IDs |
| [IPTV Nexus](https://github.com/dearbulut/iptv) | Updated September 17; derives from iptv-org | Alternative URLs, not independent evidence of reliability |
| [pinkisso](https://github.com/pinkisso/mored) | Updated September 17 | Maintained pointer for Sözcü's YouTube broadcast; depends on upstream renewal |

On 2026-11-02, IPTV-TR was disabled because `box.m3u` returned HTTP 404.
Its [current main commit](https://github.com/ilyswch/IPTV-TR/commit/5a9cbd716df1d0d1dabc2b8cfab30fecf2cb703b)
contains only `.gitignore`; no replacement playlist is present. The disabled
source record is retained for provenance. Other catalogs remain enabled.

Removed the broad World IPTV Checker source because it contributed no selected
channels in the preceding report. Expanded international allowlists with public
news, weather, free ad-supported entertainment and Dutch regional/music TV.
Free-TV's apparent CNN US entry was a `cnn_slate` endpoint and was excluded.
Radio, obvious subscription-channel entries, and anonymous-IP entries from bulk
catalogs are filtered.
On 2026-10-11, Eurosport 1/2 and their Turkish editions were added to the shared
exclusions after catalogs introduced third-party relay URLs. These subscription
sports feeds appear in [TV+ packages](https://tvplus.com.tr/paketler); the relay
listings do not establish free broadcaster-authorized sources.

On 2026-10-17, beIN Sports 1–5 relays newly listed by IPTV Nexus were added
to the shared exclusions before probing. The [broadcaster package FAQ](https://www.bein.com/en/ufaq-category/stream-support-package/)
confirms subscription access. Catalog IDs and names are both filtered so
regional metadata changes cannot admit these subscription sports feeds.

On 2026-10-25, FX Türkiye newly introduced by iptv-org and IPTV Nexus was
added to the shared exclusions by canonical ID and name. The [TV+ channel list](https://tvplus.com.tr/destek/sss/tvplus-kanallari)
includes FX, its [subscription FAQ](https://tvplus.com.tr/destek/sss?title=ip-tv)
requires a subscription for channel viewing, and [Tivibu packages](https://www.tivibu.com.tr/paketler)
promote FX as subscription content. A public catalog or geo label does not
establish a free broadcaster stream. Source-labelled geo entries were not probed.

On 2026-12-15, the Turkish-language catalog added an OSN relay for
Investigation Discovery. The shared URL filter excludes that relay.
The [e& UAE channel list](https://www.eand.ae/en/c/home/plans/details/channel-list/neo-fusion-5g.html)
lists Discovery ID Xtra HD in the OSN add-on.

On 2026-12-17, the shared URL filter was extended to cover the OSN Yahala,
OSN Yahala Bil Arabi, and beIN Cartoonito MENA relays introduced by the
catalogs. The channels appear in the providers' lineups.
[OSNtv Connect](https://corporate.osn.com/en-ae/tv-packages/osntv-connect)
and [beIN MENA channel list](https://assets.bein.com/mena/sites/4/2026/12/DEC_AR_TO_EN.pdf#page=16).

On 2026-10-26, the identifier-less `NOW TV` row from IPTV-TR was excluded.
The shared `NOW.tr` → `NOWTV.tr` alias merges identified rows across
iptv-org, IPTV Nexus and discevisita. Their master and direct 720p variant
use the same Turknet CDN feed and both decoded H.264/AAC during review;
the alias keeps NOW in one channel group when catalog metadata differs.

On 2026-10-26, QVC UK, Beauty, Extra and Style were given stable broadcaster
HLS masters after Free-TV’s fixed `/3/3.m3u8` renditions returned 404.
The masters are listed by [iptv-org UK](https://iptv-org.github.io/iptv/countries/uk.m3u);
[QVC’s official live page](https://www.qvcuk.com/content/shop-live-tv.qvc.html)
confirms free live viewing. All four decoded H.264 360p with AAC audio, recent
timestamps and advancing media sequences. Each rebuild must verify progression.

The research also examined live-TV aggregator pages, including
[Canlitv.com](https://canlitv.com/cnn-turk-izle-1), Canlitv.me and Canlitv.watch.
An embedded YouTube player or a short-lived signed URL is not automatically a
stable URL that IPTV Smarters can reuse.

### Channels specifically requested

- **Regional CDN repair, October 2:** twelve previously selected channels failed
  because `edge1.socialsmart.tv` served a certificate for `*.taksimbilisim.com`.
  Current Bir TV and Fortuna catalog entries already used
  `edge.taksimbilisim.com`. Keeping the existing channel paths on that canonical
  host restored all twelve candidates, including Çay TV, Kanal 32/33 and TV 1/52.
  This host migration was inferred from the catalog and certificate, then
  verified with normal TLS checks, recent HLS timestamps, advancing windows and
  decoded video/audio. The repaired provider URLs and their provenance are
  recorded in `sources.json`; each requires live progression on every rebuild.

- **Tele1, October 18:** the catalog URL
  `https://tele1-live.ercdn.net/tele1/tele1.m3u8` exposed a frozen HLS window.
  Require live progression and decoded video on every rebuild. The
  [official live page](https://www.tele1.com.tr/canli-yayin/) embeds YouTube;
  a temporary signed YouTube URL was not added as a stable source.
- **Haber61 TV, October 16:** both catalog URLs (`cdn-haber61tv.yayin.com.tr`
  and `win8.yayin.com.tr`) exposed a frozen HLS window during source research.
  Require live progression as well as decoded video on every rebuild so cached
  segments cannot qualify the channel for publication. No replacement URL or
  geo exemption was added.
- **360, October 15:** the [official live page](https://www.tv360.com.tr/canli-yayin)
  publishes `https://turkmedya-live.ercdn.net/tv360/tv360_720p.m3u8`.
  This direct variant decoded four seconds of H.264 720p video with AAC audio
  and an advancing HLS window after the catalog master timed out. No program
  timestamps or explicit expiry are exposed; require progression and decoding
  on every rebuild.
- **Aras TV, October 13:** the [official website](https://aras.tv/) player
  uses `https://2.rtmp.org/tv217/yayin.stream/playlist.m3u8`; the catalog
  `1.rtmp.org` URL returned 404. The official entry point decoded four seconds
  of H.264 720p video with AAC audio and an advancing HLS sequence. It exposes
  no program timestamps or explicit expiry; every rebuild requires progression
  and actual video decoding.

- **TVNET:** its [official live page](https://www.tvnet.com.tr/canli-yayin)
  supplied an updated HLS path on September 30 after the catalog path returned
  404. The new endpoint decoded H.264 1080p video and AAC audio with an advancing
  sequence. It exposes no program timestamps; rebuilds require live progression.

- **NTV:** its [official live page](https://www.ntv.com.tr/canli-yayin/ntv)
  embedded YouTube on September 28. The existing broadcaster CDN URL remains
  a validated candidate, but it can fail; no short-lived YouTube URL is stored
  as a static source.

- **PowerTürk TV:** on September 26 the [official PowerApp TV catalog](https://www.powerapp.com.tr/tvs/power-tvs)
  supplied a direct broadcaster HLS endpoint that decoded four seconds of H.264
  1080p video and AAC audio. Its media sequence advanced; it exposes no program
  timestamps. Rebuilds require live progression for this channel. This provides
  an alternative to the failing community relay.

- **Number1 Dance:** the MediaTriple endpoint associated with its
  [official live page](https://www.numberone.com.tr/2017/10/03/number1-dance-ty-canli-yayin-izle/)
  is delivering decodable video again. Earlier failed checks do not establish a
  permanent shutdown.
- **TV8:** on September 23 its [official live page](https://www.tv8.com.tr/canli-yayin)
  exposed a broadcaster CDN URL that decoded H.264 1080p video and AAC audio.
  The builder tries that source first. On December 14 the official CDN failed
  to decode and the catalog stream timed out. The [Canlitv player](https://canlitv.com/tv8-izle-4)
  supplied a community relay with an advancing HLS window and decodable H.264
  1080p video and AAC audio. Its HLS playlist exposes no program timestamps,
  and the provider key may change. All candidates share `TV8.tr`.
- **Koza TV:** the [official live page](https://www.kozatv.com.tr/canli) embeds
  its YouTube broadcast. The builder discovers that embed and stages a 720p
  audio-inclusive master on each rebuild. Its YouTube DVR playlist includes
  about an hour of history, so validation reads through to the live edge.
  Koza TV and TV8 are required channels.
- **TV42:** on October 4 the [official website](https://www.tv42.com.tr/)
  published a working HLS endpoint while the older catalog URL timed out. It
  decoded H.264 480p video and AAC audio, with recent program timestamps and an
  advancing media window. The broadcaster endpoint is now preferred and must
  pass live progression and decoding checks on every rebuild.
- **Sözcü TV:** on September 18 the community `szcytbe` pointer froze at
  05:02 UTC. Its segment sequence and media bytes stopped changing. The official
  [live page](https://www.szctv.com.tr/canli-yayin-izle) embeds a current YouTube
  broadcast. Each refresh reads that embed again, extracts fresh HLS URLs and
  creates 1080p and 720p masters including audio. Each published version must pass timestamp,
  live-progress and video/audio decoding checks before being published. The
  community pointer remains a tested fallback candidate, not a geo exemption.
- **CNN Türk:** the official duhnet URL returns 403 from this network. The former
  manual geo exemption was removed: 403 alone does not prove a geo restriction.
  On October 2, the [Canlitv player](https://canlitv.com/cnn-turk-izle-1)
  supplied a relay that decoded H.264 1080p video and AAC audio without special
  player headers. Its channel hash was identical to the link checked October 1
  and remained playable more than 24 hours later. No explicit expiry is exposed;
  this does not guarantee the key will never change. An advancing HLS window
  and a CNN Türk picture with the current on-screen clock were verified. This
  community relay is now a fallback; it is not broadcaster-owned and exposes no
  program timestamps. All CNN Türk candidates require live progression and
  decoding on each rebuild.
  On October 31, the old relay key returned 403. The same
  [public player iframe](https://canlitv.com/player/index.php?id=11222&mobile=0)
  published a replacement key that matched across repeated requests and decoded
  H.264 1080p video with AAC audio and an advancing HLS window. No explicit expiry
  is exposed in its URL or master; provider key changes remain possible. The
  relay URL was updated and retains the progression and decoding requirements.
  On November 1, the player switched back to its earlier key while the October 31
  key returned 403. The current player URL passed H.264/AAC decoding and live
  progression again. Provider keys can change between maintenance runs; the
  configured relay was updated to match repeated current-player requests.
  A [publicly submitted relay](https://github.com/iptv-org/iptv/issues/41007) previously
  decoded successfully and its picture was checked for CNN Türk identity, but
  timed out during the October 2 checks. It is an
  explicit exception to bulk anonymous-IP filtering; the operator and long-term
  uptime are unverified. The issue was rejected by iptv-org because the channel
  is on its blocklist, so it must not be presented as an approved iptv-org entry.

## Validation and its limits

For every non-geo candidate in the default mode, FFmpeg opens the actual URL
that would be published and decodes about four seconds of its first video stream
and its first audio stream when available. A successful process must produce at
least eight video frames and sufficient decoded duration. This rejects audio-only
streams, fake media, inaccessible HLS resources and decoder failures. Each process
has a hard deadline, in addition to network timeouts. HLS initialization sections,
keys and separate audio are handled by FFmpeg. Only HTTP(S) inputs are accepted.

HLS program timestamps are checked before decoding. The end of the latest
dated media segment must be within 15 minutes of the current time; durations
between timestamp tags are included. This caught the stale Sözcü feed. Sözcü also requires an advancing media
sequence (or new segment paths if no sequence is supplied) over up to three
target durations, capped at 60 seconds; ended playlists and query-token-only
changes fail. This detects frozen HLS windows, but does not prove the content
itself is never repeated. For
streams without program timestamps, freshness is explicitly `unknown` rather
than claimed as verified. Geo exceptions still bypass all these checks.

The report records `video_decoded` with frame count, duration, codec and size.
This tests one rendition at one moment from this machine. It does not certify
all adaptive renditions, Google TV codec support, continuous uptime, channel
identity for every entry, or future availability. The output keeps the original
master URL so clients can choose quality.

As requested, entries **labelled geo-restricted by a source are retained without
network or decoder checks** when no decoded alternative exists. Their status is
`geo_skipped`, meaning playback is unverified; upstream labels may themselves be
wrong. Unlabelled 403/451 failures are not silently reclassified as geo-blocking.

## Selection and configuration

Sources are ordered by preference. The first decoded candidate for a channel is
selected; a source-labelled geo candidate is a fallback.
`max_streams_per_channel` allows two validated Sözcü alternatives; all other
channels keep one. `require_live_progress` enables the moving-window check for
configured channel IDs. Identical URL/header
requests are checked once, and identical selected streams are deduplicated.
Channel grouping uses `tvg-id` and unambiguous normalized names. Quality suffixes
are collapsed, while regional editions remain separate. Explicit ID aliases fix
known metadata differences, including Habertürk, CBS News and Dutch regionals.
Legacy TRT Spor 2 entries are removed in favor of TRT Spor Yıldız to prevent duplication.

A source can be a playlist, `"type": "stream"`, or `"type": "youtube"`.
YouTube sources read the official live-page embed and generate configured
`heights` at `publish_base`, using the repository `streams/` directory.
Set `master_prefix` for additional channels so they get distinct master filenames.
Playlist sources support
`include_groups`, canonical `include_ids`, `exclude_ids`, `exclude_url_patterns`,
`exclude_name_patterns` and `id_aliases`. Aliases are applied before filtering.
`playlist_defaults` supplies shared filters; source exclusion lists are added to
those defaults. Direct stream entries are individually reviewed and do not use
bulk-playlist filters. Use `"enabled": false` to disable any source.

The builder preserves channel metadata and supplied player headers. HTTP source
fetches support gzip. It reports malformed entries and failed sources. Required
channel IDs are publication guards. If any channel listed in `required_channels`
cannot be retained, or if no entries survive, the run fails and leaves the prior playlist unchanged.
The report is still written with the failure reasons. Files are replaced atomically.
