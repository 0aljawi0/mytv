# Change Log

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
