# Change Log

## 2026-12-03 - Ganti stream RCTI/SCTV/GTV/ANTV ke non-DRM, hapus duplikat

### Changes
- RCTI: ganti ke `allcutv.rctiplus.id/rcti2023.m3u8` (HLS, non-DRM, terverifikasi 200), hapus clearkey + duplikat "(Alt)".
- SCTV: ganti ke `202.150.172.59/SCTV/tracks-v1a1/mono.m3u8` (non-DRM, iptv-org check:passed), hapus dens.tv (404).
- GTV: ganti ke `r-plus.sedotcw3.workers.dev/index.m3u8?id=gtv` (non-DRM, terverifikasi 200), hapus duplikat mncmedia.
- ANTV: ganti ke `proxy-v.rctiplus.id/live/web/antv/index.m3u8` (non-DRM, iptv-org check:passed), hapus dens.tv (404).
- Satu stream per channel, tidak ada duplikat, tidak ada DRM/clearkey.

## 2026-12-03 - RCTI DRM (clearkey) & hapus MNC; EPG refresh

### Changes
- RCTI sekarang pakai stream MPD + clearkey DRM (license_type=clearkey,
  license_key, manifest_type=mpd, referer visionplus.id, UA Chrome/65) untuk
  Kodi.
- Dihapus MNC (MNCTV) dari `djangitv.m3u` dan `epg.xml` (15 channel tersisa).
- GTV: rctiplus FTA non-DRM HLS. SCTV / ANTV: DensTV flashcon (DENSGO UA +
  Referer/Origin).
- Refreshed `epg.xml` dari upstream `dhasap/dhanytv`, difilter ke 15 channel
  djangitv; EPG mencakup 2026-12-01 s/d 2026-12-08.
- Backed up EPG sebelumnya: `epg.xml.20261203_124217.bak`.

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