# Train or bike

Live NYC trip planner: uses your location and a destination to pick the subway
train to take (live MTA real-time arrivals, up to one transfer), your ETA, and
whether a Citi Bike classic or e-bike (live dock data) is faster, with
approximate cost. Prices and walking pace are editable under Settings.

Served with GitHub Pages: https://johnnyandgustavo-cell.github.io/nyc-trip/

## Links (for you or an assistant)
- `?from=home&to=work`, `?from=work&to=home`
- `?to=work` / `?to=home` start from your current location (or Home if location isn't available)
- `from` and `to` take `home`, `work`, `here`, an address, or `lat,lon`

The page shows a plain-language summary under the main answer, sets the tab
title to the train and arrival time, and writes structured data to the
`<script id="trip-json">` block.
