# docker-templates

Unraid Community Apps templates for the self-hosted projects of [`<abrechen2 />`](https://www.abrechen2.de/).

## Templates

| File | App | Project |
|---|---|---|
| [`my-sublarr.xml`](my-sublarr.xml) | **Sublarr** — subtitles for anime and series, translated by a model that runs on your own machine | [Abrechen2/sublarr](https://github.com/Abrechen2/sublarr) |
| [`my-finalarr.xml`](my-finalarr.xml) | **Finalarr** — tells you once when a season is complete in your Sonarr library | [Abrechen2/Finalarr](https://github.com/Abrechen2/Finalarr) |
| [`my-travstats.xml`](my-travstats.xml) | **TravStats** — travel logbook on your own server: flights, trains, hotels, cruises | [Abrechen2/TravStats](https://github.com/Abrechen2/TravStats) |
| [`my-travstats-db.xml`](my-travstats-db.xml) | **travstats-db** — PostgreSQL 15 + PostGIS 3.4 companion DB | [postgis/docker-postgis](https://github.com/postgis/docker-postgis) |

The `my-` prefix is Unraid's convention for user-added templates. Each XML is self-contained — install order, ports, volumes, env-vars and troubleshooting live inside the template's Overview.

## Install

**Unraid Community Apps (preferred):** search the app name in the **Apps** tab.

**Manual install (while CA approval is pending):** Unraid → **Docker** tab → **Add Container** → paste the raw URL of the XML into the **Template** field. Unraid pulls it directly.

## License

AGPL-3.0-or-later.

---

A project by [`<abrechen2 />`](https://www.abrechen2.de/) — `// Self-built. Self-hosted.`
