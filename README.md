# Speed and red-light camera lists

Fixed speed and red-light cameras, compiled from public city sources.

| Area | File | Cameras | Source |
|---|---|---|---|
| San Francisco Bay Area | `cameras.json` | Speed: San José, San Francisco, Oakland. Red light: San Francisco, San José, Fremont, Napa | City publications |
| Los Angeles | `regions/los-angeles.json` | Speed | [LADOT Speed Safety System](https://ladot.lacity.gov/speed-safety-system) |
| New York City | `regions/new-york-city.json` | Speed and red light | [NYC Open Data](https://data.cityofnewyork.us/d/pvqr-7yc4): places named in recent camera tickets, matched to the city's street centerline |

`regions.json` lists the areas, their edges and list dates. Each file's `programs` gives its sources.

The lists may be incomplete, out of date or slightly off, and are not affiliated with or endorsed by any city.
Always obey posted limits and signals.

Road geometry for the Bay Area and Los Angeles © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright);
those two lists are available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
