# TripWise — Smart Travel Planner

**Author:** Potlacheruvu Shreyas

- **GitHub repository:** [Repository](https://github.com/PotlacheruvuShreyas?tab=repositories)
- **Live website:** [Live_link](https://potlacheruvushreyas.github.io/Smart-Travel-Planner/)

## Project description
TripWise is a single-page travel planning website built with HTML, CSS and vanilla JavaScript in one file (`index.html`). Users can search a destination, check its weather and local time, convert a budget, plan a day-wise itinerary, compare two places and save multiple trips.

## Problem statement
Planning a trip usually means switching between a weather site, a currency converter and a notes app. TripWise brings live destination data and the user's own plan together in one place, and keeps the plan after a browser refresh.

## Features
- Destination search with loading, empty, error and retry states
- Current weather (temperature, condition, wind, humidity, rain probability, sunrise, sunset) and seven-day forecast
- Destination details: region, coordinates, timezone, population, live local time
- Currency converter with validation, rate and rate date
- Itinerary: add, view, edit, delete, filter by date and category, sort by time, daily totals
- Budget: total, spent, remaining, daily average, spend by category, percentage used
- Saved trips: save, open, rename, change dates, duplicate, delete, multiple destinations
- Favourite destinations, light and dark theme, responsive layout
- LocalStorage persistence with handling of corrupted data

## Advanced features (five chosen)
1. Destination comparison
2. Debounced search (450 ms)
3. Request cancellation with `AbortController`
4. Overlapping activity detection
5. Dark mode

Also included: favourite destinations, duplicate trip, multiple destinations per trip, budget analytics, print itinerary and JSON export.

## APIs used
| API | Used for | Endpoint |
|---|---|---|
| Open-Meteo Geocoding | City search | `https://geocoding-api.open-meteo.com/v1/search` |
| Open-Meteo Forecast | Current weather and forecast | `https://api.open-meteo.com/v1/forecast` |
| Frankfurter (v1) | Currency list and exchange rates | `https://api.frankfurter.dev/v1/` |

No API keys are needed. Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0). Exchange rates by [Frankfurter](https://frankfurter.dev/).

## How to run
1. Clone or download the repository.
2. Open `index.html` in a modern browser, or right-click it in VS Code and choose **Open with Live Server**.
3. An internet connection is required for search, weather and currency data.

No installation or build step is needed.

### Try it
1. Search `Paris` and select Paris, France.
2. Enter a budget in INR, convert it to EUR, and press **Use as trip budget**.
3. Press **Save trip** and choose five days of dates.
4. Open **Itinerary** and add activities.
5. Open **Compare** and choose London.
6. Refresh the browser. The trip is still there.

## Project structure (modules inside `index.html`)
| Module | Responsibility |
|---|---|
| `App` | Start the application and load initial data |
| `Store` | Central state |
| `Api` | Requests, timeout, cancellation |
| `Render` | DOM rendering |
| `Events` | Event listeners and delegation |
| `Storage` | LocalStorage |
| `Search`, `Weather`, `Currency`, `Itinerary`, `Trips`, `Compare` | Feature logic |
| `Validation` | Form and business rules |
| `Utils` | Dates, times, formatting, helpers |

## DOM manipulation
All dynamic content is built with `document.createElement`, `append` and `replaceChildren`; text is inserted as text nodes, never as HTML. Classes and attributes are updated to show the active view, theme, conflicts, loading and validation states. Search results store city details in `data-*` attributes, and one delegated click listener reads `data-action` to handle every dynamic button.

## Asynchronous JavaScript
API calls use `fetch` with `async/await` and `try/catch`. `Promise.allSettled` runs weather and currency requests together, so one failure does not block the other. `AbortController` cancels outdated requests and times out slow ones. `setTimeout` powers the debounced search and `setInterval` updates local time.

## LocalStorage
| Key | Stores |
|---|---|
| `tripwise.trips` | Saved trips with destinations, budget and activities |
| `tripwise.draft` | The unsaved plan |
| `tripwise.favourites` | Favourite destinations |
| `tripwise.theme` | Selected theme |
| `tripwise.lastTrip` | Last opened trip |
| `tripwise.lastDestination` | Last selected destination |

Weather and exchange rates are kept only in application state. Damaged data is backed up under a `.backup` key and skipped.

## Validation and error handling
- Search: not empty, at least two characters
- Amounts: required, numeric, greater than zero, currencies selected and different
- Activity: title, date, start, end and location required; end after start; cost not negative
- Trip: name and dates required; end not before start; at most 90 days
- API failures, timeouts and bad responses show a message with a **Retry** button

## Responsive behaviour
On desktop there is a left sidebar and two-column cards. Below 1000px cards stack and the forecast scrolls sideways. Below 760px the sidebar becomes a bottom navigation bar and the search takes the full width.

## Screenshots
Add your images to a `screenshots/` folder.

![Dashboard](screenshots/dashboard.png)
![Itinerary](screenshots/itinerary.png)
![Comparison](screenshots/compare.png)
![Saved trips](screenshots/saved-trips.png)
![Mobile view](screenshots/mobile.png)

## Known limitations
- Data is stored in one browser only; there is no login or sync.
- Changing the budget currency does not convert existing activity costs.
- Frankfurter does not cover every currency (for example AED or NPR).
- The country-to-currency list covers common destinations only.
- The forecast shows the next seven days, not your trip dates.
- Trips can be exported but not imported.
- Open-Meteo's free service is for non-commercial use.

## Future improvements
Import trips, map view, drag-and-drop ordering, weather-based suggestions, per-activity currencies and offline support.
