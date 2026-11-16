# Daily

Open **Daily** for Weather, Transport and Headlines. The sidebar changes pages; page-level controls switch the relevant views. Setup stays in **Settings → Integrations → Daily**.

## Weather

Search for a location and choose an autocomplete result so its coordinates are saved with the label. Select temperature units. The default weather source is Open-Meteo. The weather page shows the current conditions and forecast with dot-style weather glyphs. A custom compatible source URL and optional key can be configured in Integrations.

## Transport

Select the TfL lines you use from the line dropdown, or show all lines. The transport page displays service status; the homepage highlights disruptions. Custom source responses must match Omnix's expected schema. This is line-status aggregation, not a promise of nationwide live departure boards.

## Headlines

Add named RSS/Atom feed URLs in Integrations. News is deduplicated, and external headlines open their source. Configure headline notifications in [Notifications](Notifications-and-Firebase). URLs must pass public-fetch security checks; private-network targets and oversized/unsupported responses are rejected.

Provider errors retain saved data and expose stale/error status. Home section visibility is controlled through [Customize](Homepage), while integration-level daily widget switches remain supported.
