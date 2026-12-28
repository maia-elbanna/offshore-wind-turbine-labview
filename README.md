# Offshore Wind Turbine Monitor

A LabVIEW application that simulates an offshore wind farm and monitors it in real time. Individual assignment for EE003-3-1-ESA Engineering Software Applications at Asia Pacific University.

![Front panel](images/front-panel.png)

## Features

- Power output for one turbine and the whole farm from wind speed and turbine count
- Power split into residential, industrial and grid supply
- Maintenance mode for a chosen turbine, logged to a CSV file
- Adjustable update delay
- Electricity price and hourly revenue for seven countries
- Remote monitoring in a web browser through DataSocket

## Files

| File | Purpose |
|---|---|
| `Main.vi` | Main application |
| `Delay_Controller.vi` | Controls the update delay |
| `Electricity_Pricing.vi` | Builds the price and revenue summary |
| `write spreadsheet.vi` | Writes maintenance events to CSV |
| `OWT_Web.vi` | Receives the data for the web view |
| `docs/flowcharts.drawio` | Flowchart for each VI |
| `docs/eventLogging_sample.csv` | Sample event log |

## Run it

You need LabVIEW 2025 Q3 or later. Keep all the VIs in one folder, open `Main.vi` and click **Run**.

For the web view, start the NI DataSocket Server, run `OWT_Web.vi`, and publish it with the LabVIEW Web Publishing Tool on port 8000.

## Screenshots

### Block diagram
![Block diagram](images/block-diagram.png)

### Maintenance mode
![Maintenance mode](images/maintenance.png)

### Web view
![Web view](images/web-panel.png)
