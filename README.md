# Shadow Watch windows

The detailed windows used by [Shadow Watch](https://civfarmer.com/projects/shadow-watch/) and [Shadow and Sanctions Watch](https://civfarmer.com/projects/shadow-watch-together/): ships broadcasting hour by hour, the satellite record for Shadow Watch's five windows, and every tanker's own track through the Danish straits. The daily satellite sightings themselves are kept once, in [shadow-watch-archive](https://github.com/civfarmer/shadow-watch-archive).

## What is in it

- `hourly/<window>/hYYYYMMDD.bin`: ships broadcasting their transponders, hour by hour, in cells of a hundredth of a degree. Each record is a cell, an hour of the day and the number of vessels broadcasting from it. No names.
- `scenarios/<window>.json`: Shadow Watch's windows: radar and optical detections, loitering, meetings at sea and transponder gaps, vessel identities and the radar scenes over the box.
- `tracks/denmark-2025/` and `tracks/denmark-2026/`: tanker positions from Danish coastal stations, one every three minutes, from the German Bight and the mouth of the Eider to Bornholm, with the silences found in them and the tankers on a sanctions list.

## Sources

- Hourly presence, detections, events and identities: Global Fishing Watch, datasets public-global-presence, public-global-sar-presence, public-global-sentinel2-presence, public-global-loitering-events, public-global-encounters-events, public-global-gaps-events and public-global-vessel-identity, through the Global Fishing Watch API version 3. CC BY-NC 4.0, © Global Fishing Watch.
- Radar scenes: Sentinel-1 scene footprints from the Copernicus Data Space Ecosystem catalogue. Contains modified Copernicus Sentinel data.
- Tanker positions: Danish Maritime Authority, historical AIS data, 1 April to 30 June 2025 and 1 April to 31 May 2026, downloaded on 23 December 2026. Public sector information under Danish Act no. 596 of 24 June 2005.
- Sanctions list matches: OpenSanctions vessel entities, snapshot of 2 August 2026, matched on IMO number. CC BY-NC 4.0.

Pulled in December 2026 and not changed since. Nothing here is generated: every point is a dated record.

Compiled by Christopher Farmer. Non-commercial use only, under the terms above.
