# Changelog

All notable changes to Vremenska postaja Žiri are documented here.

## [1.4.1] - 2027-01-01

### Fixed
- When the 5-minute table stops updating (newest row older than 30 minutes),
  temperature, humidity, wind speed and rainfall now come from the page header
  instead of the old row. The other table sensors show *unknown*, and
  *Zastareli podatki* stays on.
- PM/AQI: the spreadsheet and sheet name are now read from the site once an
  hour, so the sensors keep working when the station starts a new spreadsheet.
- PM/AQI: today's date follows station time, not Home Assistant's time zone.

## [1.4.0] - 2026-10-01

### Added
- **Options** (Settings → Devices & services → Vremenska postaja Žiri →
  Configure): switch data groups on or off (today's extremes, yesterday, this
  year's records, river Sora, snow, air quality), set the weather update
  interval (5–60 min) and the river warning level. Switched-off groups are not
  fetched and their sensors are removed; switching them back on recreates them.
- **River Sora trend** sensors (*Trend vodostaja Sore*, *Trend pretoka Sore*:
  rising / falling / steady), read from the data sheet behind the site's
  river page.
- **Visok vodostaj Sore** safety binary sensor: on when the river is at or
  above your warning level (default 200 cm, the lowest warning line on the
  site's chart). Attributes include the level, trend and the site's warning
  lines.
- **Yesterday** sensors: max/min temperature, rain and strongest gust.
- **This year's records**: max/min temperature, total rain, wettest day and
  hour, strongest gust, longest dry and rainy spell — each with the date set.
- **Repairs**: a page that has failed for 3 hours raises a warning under
  Settings → Repairs; it clears itself when the page works again or when its
  group is switched off.
- **Diagnostics download** with every source's last success, current error and
  the latest data.

### Changed
- Minimum Home Assistant version for HACS is now 2024.12 (needed by the
  options dialog).

## [1.3.0] - 2026-10-01

### Changed
- On header fallback, **Datum** and **Čas meritve** show when the page was
  fetched (station time) instead of *unknown*. **Zastareli podatki** stays
  *unknown* in this mode, because the fetch time is not a measurement time.

## [1.2.1] - 2026-10-01

### Added
- **Integration icon.** Home Assistant shows it on the
  integration card, in Devices & services and in the add-integration dialog,
  instead of the generic placeholder. Needs a Home Assistant version that
  loads brand images from custom integrations (confirmed on 2026.7); older
  versions keep the placeholder.

## [1.2.0] - 2026-10-01

### Added
- **Vir podatkov** diagnostic sensor showing where the weather values come
  from: `table` (Tabela) or `header` (Glava strani, the fallback). It is an
  enum sensor, so automations can trigger on it.
- **River Sora** sensors: water level (cm), flow (m³/s, with the site's
  description such as *mali pretok*) and water temperature.
- **Snow** sensors: total depth and fresh snow from the daily 7:00 measurement.
  Measurements older than 3 days show *unknown* rather than a stale value.
- **Today's extremes**: max/min temperature, humidity and pressure, strongest
  gust, max 10-minute wind, heaviest rain rate, most rain in an hour, max UV —
  each with a `time` attribute — and the current dry and rainy spell in days.
- **Smer vetra** sensor with the wind direction as a compass point.
- **Zastareli podatki** problem sensor, on when the newest table row is more
  than 30 minutes old.

### Changed
- Every page is now fetched and fails independently. Previously a failure in
  the weather table also skipped the PM/AQI fetch. Slow-changing pages are
  fetched less often (today's extremes and river every 15 min, snow hourly).
- Requests use Home Assistant's shared HTTP session, and HTML parsing runs off
  the event loop.

### Fixed
- **Sončno obsevanje** used the unit `W/m2`, which Home Assistant rejects for
  irradiance; it is now `W/m²`. Home Assistant may ask you to confirm the unit
  change for long-term statistics under Developer tools → Statistics.

## [1.1.0] - 2026-10-01

### Added
- **Header fallback.** When the 5-minute data table is missing, empty
  (*"No data rows found in table"*, typical at the start of a month) or has an
  unexpected layout, temperature, humidity, wind speed and rainfall are read
  from the current-values line in the page header instead of the update
  failing. The other weather sensors show *unknown* until the table returns.
  A log line at info level marks each switch between table and header.
- Installable and updatable through **HACS** as a custom repository.
- Slovenian and English translations for the setup dialog.

### Changed
- Repository restructured to the HACS layout
  (`custom_components/vremenska_postaja_ziri/`). The integration domain is
  unchanged, so existing installs keep their entities and history.
- `beautifulsoup4` is now declared in the manifest requirements.

## [1.0.0] - 2025

### Added
- Initial release: weather sensors from vreme-ziri.si and PM/AQI sensors from
  the station's dust sensor.
