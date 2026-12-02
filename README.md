# Pubs of NZ

A phone-friendly map of the 25 pubs in George Lockyer’s *Iconic Kiwi Pubs: From Mangonui to Bluff* (ISBN 9781776890811).

**Live:** https://davidsteelerose.github.io/pubs-of-nz/

This is a **separate public app** from [Places Map](https://davidsteelerose.github.io/places-map/). It does not use GPS logs, Tailscale, or the Pi.

## Files

| File | Role |
|---|---|
| `index.html` | Leaflet map (South / North chips, search, list, Near me) |
| `pubs.json` | Canonical records: id, name, island, address, lat/lon, book page |
| `pubs.geojson` | Same points as a FeatureCollection |

## Data notes

- **Names and chapter page numbers** come from the book’s contents list.
- **Coordinates are not from the book.** They were geocoded 2026-12-02 with OpenStreetMap Nominatim, plus official or listing addresses where OSM had no named amenity. The `geocode` field on each record says which.
- Not affiliated with the author or publisher.
- **Near me** uses the browser’s geolocation in your session only. Nothing is uploaded.

## Run locally

Open `index.html` over a tiny static server (file:// will block `fetch("pubs.json")` in some browsers):

```bash
python3 -m http.server 8080
```

Then http://127.0.0.1:8080/

## Hosting

GitHub Pages, `main` branch, `/`. No Pi service, no Funnel, no overlap with `davidsteelerose/places-map`.
