# Indian Airlines Performance Dashboard

An interactive **Power BI dashboard** for exploring airline performance across major Indian airlines. The report presents passenger traffic, airline ratings, monthly passenger trends, aircraft and operational indicators, and estimated financial performance.

## Dashboard Preview

### Air India
![Air India dashboard](assets/air-india.png)

### Akasa Air
![Akasa Air dashboard](assets/akasa-air.png)

### IndiGo
![IndiGo dashboard](assets/indigo.png)

### SpiceJet
![SpiceJet dashboard](assets/spicejet.png)

## Project Overview

This project uses a flight dataset and a Power BI report to provide a visual overview of airline and flight performance. Users can select an airline and filter the report using the available route and destination-city slicers.

## Dashboard Highlights

- **Airline selection:** compare Air India, Akasa Air, IndiGo, SpiceJet and Star Air.
- **Passenger metrics:** view total passengers and passenger capacity.
- **Airline ratings:** compare average customer ratings.
- **Monthly passenger trend:** explore passenger volume across the months.
- **Passenger comparison:** compare passenger totals by airline.
- **Estimated profit:** view the estimated profit distribution by airline.
- **Operational indicators:** explore CO₂ per passenger, fuel efficiency and average flight duration.
- **Interactive filters:** use the route and destination-city slicers to refine the report.

## Files Included

| File | Description |
|---|---|
| `Airline.pbix` | Power BI report |
| `Indian_Airlines_Dataset.xlsx` | Excel source dataset |
| `Project-Demo.mp4` | Project walkthrough video |
| `assets/` | Dashboard preview screenshots |

## Dataset

The Excel workbook contains two sheets:

- `Flight_Data` — 40,000 flight records with 38 fields, including airline, route, aircraft, passenger, delay, fare, revenue, fuel, emissions, customer rating and estimated profit fields.
- `Aircraft_Images` — airline and aircraft display information with image URLs and alt text.

Some fields are explicitly marked as estimates in the source dataset (for example, estimated fuel use, emissions, operating cost and profit). Treat these as dataset estimates rather than audited real-world figures.

## Tools & Technologies

- **Microsoft Power BI Desktop** — report building and interactive visualisation
- **Microsoft Excel** — dataset format and source data

## How to Use

1. Download or clone this repository.
2. Open `Airline.pbix` in Power BI Desktop.
3. If Power BI requests the source file, select `Indian_Airlines_Dataset.xlsx` from this repository folder and apply the changes.
4. Use the airline selector, route filter and destination-city filter to explore the report.

## Repository Structure

```text
Indian-Airlines-Power-BI/
├── Airline.pbix
├── Indian_Airlines_Dataset.xlsx
├── Project-Demo.mp4
├── README.md
└── assets/
    ├── air-india.png
    ├── akasa-air.png
    ├── indigo.png
    └── spicejet.png
```

## Author

**Vikrant Kharke**

- GitHub: [@Vikrant0405](https://github.com/Vikrant0405)
- LinkedIn: [Vikrant Kharke](https://www.linkedin.com/in/vikrant-kharke/)

---

*Note: Dashboard values and visualisations are based on the project dataset and report. They should not be interpreted as verified current airline statistics.*
