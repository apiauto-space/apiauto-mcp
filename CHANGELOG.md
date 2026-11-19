# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [0.1.2] — 2026-11-19

### Changed

- Compact cars carry the API's new fields: `model_year`, `registration_date`, `power_hp`,
  `power_kw`, `power_kind` and `power_source`. Their copies in `raw` (`form_year`, Che168's
  `power_hp` and `first_registration`) left the compact form; `detail=full` still has them.
- The market notes for Korea are current: the VIN and engine size come from the Encar listing card
  (a VIN on about 7 cars in 10, the engine size on every combustion car), and power is the maker's
  rating from the API's reference table.

## [0.1.1] — 2026-11-03

### Changed

- The texts now say that this is the official MCP server from the apiauto.space team. It stays
  independent of Encar, Che168/Autohome, Copart and IAAI. The code did not change.

## [0.1.0] — 2026-11-03

### Added

- Read-only MCP server over stdio for the apiauto.space API v1: `search_cars`, `get_car`,
  `get_changes`, `list_brands`, `list_models`, `get_dictionaries`, `get_markets`, `get_usage`.
- 5 records per call by default, 20 at most, 10 with `detail=full`, explicit paging by cursor, and
  `records_charged`, `records_returned` and the quota left in each result.
- Optional `APIAUTO_MAX_RECORDS_PER_SESSION` cap on the records one server process can spend.
- Listing text returned as marked untrusted data, cleaned of hidden characters, with Markdown
  images and links and foreign URLs replaced by `[link removed]`.
- Timeouts, a response size limit, cancellation, and bounded retries that do not repeat a request
  that may already have been charged.

[0.1.2]: https://www.npmjs.com/package/apiauto-mcp/v/0.1.2
[0.1.1]: https://www.npmjs.com/package/apiauto-mcp/v/0.1.1
[0.1.0]: https://www.npmjs.com/package/apiauto-mcp/v/0.1.0
