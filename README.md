<p align="center">
  <img src="icon-512.png" width="96" alt="Rio Grande com você icon">
</p>

<h1 align="center">Rio Grande com você</h1>

<p align="center">
  <b>An open-source, honest public-transit app for Rio Grande, Brazil, a port city of ~190,000 people.</b><br>
  Open-source bus app, city agenda and open-data bridge, in one HTML file.<br>
  <a href="RioGrandeComVoce.apk">Download the Android APK</a> · <a href="docs/LEIA-ME.md">Leia em português</a> · <a href="COMO-USAR-NO-PC.md">Guia de desenvolvimento (PT)</a>
</p>

<p align="center">
  <img src="docs/screenshots/inicio.png" width="200" alt="Home: your stop and every line">
  <img src="docs/screenshots/mapa.png" width="200" alt="Map: routes, stops and buses">
  <img src="docs/screenshots/onibus.png" width="200" alt="Buses running now">
  <img src="docs/screenshots/embaixador.png" width="200" alt="Rio Grande to Pelotas intercity timetable">
</p>

---

## Why this exists

In Rio Grande (RS, Brazil), the only way to see where your bus is lives inside a single closed, proprietary app. Its data is not published as open data, so no one else can build on it.

Thousands of people depend on these buses every day: students going to FURG (the federal university), port and shipyard workers, and families heading to Cassino beach. The city has **no public GTFS feed**, no open real-time data and no alternative app.

**Rio Grande com você** is a fully open alternative built around three principles:

1. **Never lie to the rider.** All data comes from a real, linked source. Anything estimated is labeled **SIMULADO** on every screen. The app never shows a "live" position that it does not have.
2. **Respect data ownership.** It does not scrape anyone's private GPS or copy proprietary maps. It reads only public pages and official feeds. It also pushes for open data by requesting the official GTFS and GTFS-Realtime feeds under Brazil's Access to Information Law (LAI, Lei 12.527/2011).
3. **Work on any phone, with or without a server.** It runs on cheap Android phones, works offline, and needs no account or tracking.

## What it does today

| | Feature |
|---|---|
| 🏠 | **Your stop**, with the next buses, or the nearest stop by GPS |
| 🗺️ | **Map** of every line, stop and bus (OpenStreetMap + Leaflet), with "follow this bus" |
| ⏱️ | **"Vou me atrasar"** (I'm running late): counts down when *you* need to leave, using your walking time, and tells you "leave in 4 min", "leave now", "run!" or "you won't make it" |
| 🚌 | **Embaixador**: Rio Grande ⇄ Pelotas intercity timetable, with the source link and verification date |
| 📰 | **City hall news, notices and events**, read straight from the official website, on the phone itself |
| 🎉 | **City agenda**: venues and parties, but only those with a confirmed date **and** a source link |
| 🛰️ | **Ready for real-time.** The server already consumes **GTFS + GTFS-Realtime** (VehiclePositions and TripUpdates). As soon as the city publishes its feeds, real buses replace the simulated ones automatically. |

### Honest simulation while there is no open data

Until the city publishes its feeds, the app models the network with:
- real stop locations (OpenStreetMap)
- street-following routes (OSRM)
- estimated headways

From these it shows where buses *should* be. Every simulated item carries a visible **SIMULADO** badge and a disclaimer.

## Architecture

```
official sources ──► server/ (Node.js, zero dependencies) ──► /v1/*.json ──► app (PWA / Android APK)
                     ▲ optional: the APK also works with no server at all
```

- **`app.html`**: the whole app in one file. No framework and no build chain, so anyone in the city can read and change it.
- **`server/`**: a zero-dependency Node.js server.
  - Includes a GTFS and GTFS-Realtime (protobuf) parser, a city-hall news reader, Instagram/Sympla event sources and an admin panel.
  - **74 automated tests** (`node --test test/*.test.js`).
- **`apk/`**: a Capacitor 6 Android wrapper, so the phone can read public sites directly with no CORS proxy.
- **`data/`**: plain JSON files (venues, parties, intercity timetable, simulated network) that anyone can edit with a pull request.

## Run it

```bash
./build.sh                                   # builds dist/
cd dist && npx serve .                       # open in the browser
cd ../server && node --test test/*.test.js   # 74 tests
```

To build the APK, see [COMO-USAR-NO-PC.md](COMO-USAR-NO-PC.md).

## Roadmap, and where help (and AI) matters most

The app is useful today. The jump from useful to **the city's real transit infrastructure** needs steady maintenance work:

- [ ] **Official GTFS / GTFS-Realtime integration** once the LAI request is answered, plus validation and monitoring of feed quality
- [ ] **Resilient scrapers.** The city website has changed its domain and layout more than once, and each change silently breaks the news reader.
- [ ] **Accessibility review**: screen readers, high contrast and large text, for elderly riders
- [ ] **A security review** of the server and admin panel before public deployment
- [ ] **Reusable for other cities.** Any Brazilian city with a GTFS feed could run this with mostly configuration changes. Pelotas, Santa Maria and Caxias do Sul are natural next steps.
- [ ] **Releases** with signed APKs and an F-Droid listing

Tools like **Codex** fit this work well:
- reviewing pull requests from first-time contributors
- keeping parsers working as government sites change
- writing tests for GTFS edge cases
- security audits

That lets one maintainer keep civic infrastructure running for a whole city.

## Contributing

Issues and pull requests are welcome, in Portuguese or English. The easiest first contribution is adding a confirmed event (with its source link) to `data/festas.json`.

Project rules:
- Real sources only, always with a link.
- No fabricated data.
- No copying from proprietary GPS or map providers.
- Secrets live only in `.env`.

## License

[MIT](LICENSE): free to use, study, change and share.
