# Change Log

## 2026-12-03 - Better Kodi providers & EPG refresh

### Changes
- Replaced unreliable Vision+ relays for RCTI, GTV, MNCTV, ANTV, SCTV with
  non-DRM HLS providers suited for Kodi:
  - RCTI / GTV / MNCTV: rctiplus FTA (primary) + mncmedia worker (alt),
    with `#KODIPROP:inputstream.adaptive.manifest_type=hls`.
  - SCTV / ANTV: DensTV flashcon (`h217` / `h235`) with DENSGO user-agent and
    Referer/Origin headers.
- Refreshed `epg.xml` from upstream `dhasap/dhanytv` and re-filtered to exactly
  the 16 djangitv channels (channels + programmes); removed duplicate
  `GTV.id@SD`. EPG now covers 2026-12-01 to 2026-12-08.
- Backed up previous EPG: `epg.xml.20261203_124217.bak`.

## 2026-12-03 - Filter to Indonesian national TV channels

### Changes
- Filtered `djangitv.m3u` to keep only Indonesian national TV channels (16 total):
  RCTI, SCTV, Indosiar, MNCTV, GTV, ANTV, TransTV, Trans7, TVOne, MetroTV,
  KompasTV, iNews, CNBC Indonesia, CNN Indonesia, Nusantara TV, Berita Satu.
- Removed RTV, TVRI, NET.
- Removed regional TVRI stations, local TV channels, sports, movie, kids, news
  (international), and entertainment channels.
- Filtered `epg.xml` to match the remaining national channels (channels +
  programmes).
- Standardized all channel groups to `group-title="TV Nasional Indonesia"`.
- Backed up original files:
  - `djangitv.m3u.20261203_120828.bak`
  - `epg.xml.20261203_120828.bak`