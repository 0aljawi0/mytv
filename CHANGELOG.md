# Change Log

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