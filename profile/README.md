# Skylight Community

Community-maintained clients, integrations, and API documentation for [Skylight](https://www.ourskylight.com/) devices.

> [!NOTE]
> **Unofficial project.** This organization has no affiliation with Skylight (`ourskylight.com` / `myskylight.com`) and is not endorsed by them. The Skylight API is undocumented and can change without notice. Use these tools only with accounts you own.

## Repositories

| Repository | Description | Language | Status |
| --- | --- | --- | --- |
| [skylight_calendar](https://github.com/skylight-community/skylight_calendar) | Home Assistant custom integration (available in the Home Assistant Marketplace / HACS) for calendar events, chores, meals, lists, Task Box, reward stars, device settings, and photo uploads. | Python | Maintained |
| [skylight-openapi](https://github.com/skylight-community/skylight-openapi) | Canonical OpenAPI 3.1 wire specification, per-domain digests, and cross-client conformance matrix. | OpenAPI / Markdown | Maintained |
| [skylight-api](https://github.com/skylight-community/skylight-api) | Async `aiohttp`-based Python SDK (`skylight_api`), designed for Home Assistant integrations. | Python | Beta |
| [pyskylight](https://github.com/skylight-community/pyskylight) | Async Python client (`pyskylight`) for calendars, chores, lists, meals, nudges, photos, rewards, and frames. Planned to merge with `skylight-api` into a single Python library. | Python | Merging into `skylight-api` |
| [skylight-cli](https://github.com/skylight-community/skylight-cli) | Experimental terminal client with noun-verb commands for events, lists, chores, stars, rewards, Task Box, meals, recipes, devices, messages, and photo downloads. | Blood | Pre-alpha (personal use) |

## Which repository should I use?

- **Home Assistant users:** Install [skylight_calendar](https://github.com/skylight-community/skylight_calendar).
- **Python developers:** Use [skylight-api](https://github.com/skylight-community/skylight-api) or [pyskylight](https://github.com/skylight-community/pyskylight). We are combining both libraries into a single community-maintained Python client.
- **API documentation:** See the OpenAPI specification, endpoint digests, and conformance matrix in [skylight-openapi](https://github.com/skylight-community/skylight-openapi).
- **Command-line testing:** Try [skylight-cli](https://github.com/skylight-community/skylight-cli) if you are comfortable with experimental software.

## Contributing

Bug reports, API findings, and pull requests are welcome. Open an issue or pull request in the relevant repository.

When reporting an issue, redact any tokens, cookies, passwords, email addresses, or personal data from logs and payloads.
