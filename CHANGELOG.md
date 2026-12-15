# Changelog

All notable changes to `ai-signal-radar` are documented in this file.
This project follows [Semantic Versioning](https://semver.org/).

## [1.3.0] - 2026-12-07

[Published on GitHub](https://github.com/haiwei971-ui/ai-signal-radar/releases/tag/v1.3.0) on December 7 from the December 6 source commit.

- RSS readers that send a matching `If-None-Match` receive `304 Not Modified` without an XML body. The feed uses a stable ETag for unchanged results.
- RSS output filters invalid XML characters and omits malformed item URLs so one bad item cannot break the feed.

## [1.2.0] - 2026-11-30

### Added
- **Live RSS 2.0 Feed Endpoint (`GET /feed.xml`)**: Subscribe to filtered high-signal items (`?verdict=ACT_NOW&min_score=70&watchlist=...`) in any RSS reader (NetNewsWire, Feedbin, Readwise Reader, Slack `/feed`) with strict XML escaping and `http`/`https` link validation.
- **Multi-format CLI Export (`python3 radar.py export --format {rss,csv,json}`)**: Export filtered signals from SQLite to RSS 2.0 XML, spreadsheets (`CSV`), or structured `JSON` (`--output FILE` or stdout).
- **Healthcheck Endpoint (`GET /api/health`)**: Returns `{"status": "ok", "version": "1.2.0", "stats": ...}` for systemd, Docker, reverse proxies, and uptime monitors.

## [1.1.0] - 2026-11-25

### Added & Fixed (PR #1 — `codex/reliable-scan-and-delivery`)
- **Persistent per-channel notification queue (`pending_notifications`)**: Queues each enabled webhook channel in SQLite with a 300-second claim lease so failed deliveries retry automatically on subsequent scans without re-sending already delivered channels; auto-migrates existing databases.
- **Webhook & security hardening**: Accepts Slack plain-text `"ok"` responses, disables Discord `@everyone`/`@here` mention injection (`allowed_mentions`), checks Feishu/Bark body status codes, enforces `http:`/`https:` URL protocol check in Web UI (`linkFor`), and validates `Origin`, `Content-Type`, `Content-Length`, and query parameters on HTTP API endpoints.
- **CLI & config validation**: Supports `--config` and `--db` both before and after subcommands (`radar.py scan --config ...`), validates `watchlists.json` structure, and returns exit code `1` on scan/delivery errors or `2` on config errors.

## [1.0.0] - 2026-11-24

### Added
- Initial public release of single-file `radar.py` runtime, SQLite WAL store, multi-LLM scorer, dark Web UI, 5 webhook channels, bilingual docs, and `SKILL.md`.
