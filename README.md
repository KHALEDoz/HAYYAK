# HAYYAK 

### Riyadh Neighborhood Lifestyle Selection Platform

**Data Engineering | Google Cloud | Geospatial Analytics | Data Governance**

## Project Overview

HAYYAK is a data-driven platform designed to help users discover, compare, and select neighborhoods in Riyadh based on their lifestyle preferences and observed service locations.

The platform transforms raw geospatial data into meaningful insights through data processing, spatial analysis, and Google Cloud BigQuery.

Developed as a final project during the Data Engineering on Google Cloud Bootcamp at Tuwaiq Academy.

## Project Snapshot

<img width="1644" height="739" alt="Screenshot 2026-12-08 at 1 13 49 AM" src="https://github.com/user-attachments/assets/1fcfd88b-dbb5-401a-95b3-9380ae5582a7" />

| Metric | Result |
|---|---:|
| Riyadh Neighborhoods | 210 |
| Observed Service Locations | 4,575 |
| Neighborhoods with Observed Services | 159 |
| Neighborhoods with Recorded Services (%) | 75.7% |

---

## Platform Features

HAYYAK provides four core capabilities designed to simplify neighborhood exploration and support data-driven decisions.

- **Discover Riyadh:** Search neighborhoods and explore recorded services.
- **Lifestyle Matching:** Discover neighborhoods based on personal lifestyle preferences.
- **Neighborhood Comparison:** Compare recorded service availability across neighborhoods.
- **Interactive Geospatial Map:** Explore neighborhood boundaries and service locations through an interactive map.

<img width="1452" height="495" alt="Screenshot 2026-12-08 at 2 32 47 AM" src="https://github.com/user-attachments/assets/9998aab3-01e1-4007-9e52-867086ece977" />

## Neighborhood Directory

An interactive directory that allows users to explore
Riyadh neighborhoods and their recorded service locations.

### Key Features

- Search neighborhoods by name.
- Filter neighborhoods based on observed services.
- Explore restaurants, cafés, public transportation,
  sports facilities, and shopping locations.
- View aggregated service counts for each neighborhood.
- Select a neighborhood to explore its geographical location.

Service counts reflect available geospatial data and
do not guarantee complete real-world coverage.
<img width="1453" height="785" alt="Screenshot 2026-12-08 at 2 35 44 AM" src="https://github.com/user-attachments/assets/942cf360-6752-4058-bfb0-4e5bc293e10f" />


## Lifestyle Matching & Recommendation Engine

A personalized recommendation system that helps users
discover Riyadh neighborhoods based on their daily
lifestyle preferences and priorities.

### Key Features

- Customizable preference weights from 0 to 5.
- Personalized neighborhood matching scores.
- Four lifestyle categories:
  - Restaurants and cafés.
  - Public transportation.
  - Sports facilities.
  - Shopping and markets.
- Data-driven recommendations using Google BigQuery.
- Detailed breakdown of observed service counts.
- Direct integration with the interactive map
  and neighborhood comparison tools.

### Data Processing

The recommendation engine uses aggregated geospatial
indicators from the BigQuery Gold layer to generate
neighborhood matching scores based on user preferences.

Matching scores are experimental and do not represent
an official assessment of residential quality or
complete geographical coverage.
<img width="1455" height="875" alt="Screenshot 2026-12-08 at 2 38 01 AM" src="https://github.com/user-attachments/assets/9c39d790-be6c-4c83-bd04-87ec2f0026ca" />


## Interactive Geospatial Map

An interactive mapping interface designed to visualize
Riyadh neighborhood boundaries and recorded service
locations through geospatial data.

### Key Features

- Interactive neighborhood boundary visualization.
- Neighborhood selection through the map or dropdown menu.
- Service filtering by category.
- Toggle service location markers.
- Interactive zoom and map navigation.
- Direct integration with neighborhood comparison.

### Geospatial Technologies

- Google BigQuery: Geospatial data and analytical indicators.
- Leaflet.js: Interactive map visualization.
- OpenStreetMap: Base map and service location data.
- ArcGIS: Neighborhood boundary data.

### Data Integration

Neighborhood boundaries, service locations, and analytical
indicators are retrieved from BigQuery at runtime,
without relying on local fallback files.

### Data Limitations

Geospatial coverage may be incomplete. Neighborhood
boundaries are preliminary, and service indicators
are informational rather than official assessments
of residential quality.

<img width="1454" height="873" alt="Screenshot 2026-12-08 at 2 42 16 AM" src="https://github.com/user-attachments/assets/120b45d8-4d8d-4e4b-8cf7-e04272abb4c9" />



## Neighborhood Comparison & Analytics

A comparative analytics interface that allows users
to compare up to three Riyadh neighborhoods using
observed service counts and geographical density.

### Key Features

- Side-by-side comparison of up to three neighborhoods.
- Comparative visualization using horizontal bar charts.
- Service count analysis across four lifestyle categories.
- Service density metrics per square kilometer (km²).
- Dynamic neighborhood selection and removal.
- Data coverage warnings for transparent interpretation.

### Analytical Metrics

- Restaurants and cafés.
- Public transportation locations.
- Sports facilities.
- Shopping and markets.
- Service density per square kilometer.

### Data Quality & Governance

The comparison module presents observed quantitative
indicators without assigning an overall neighborhood
quality ranking.

Geographical coverage remains unverified, and the
results should not be interpreted as definitive
assessments of neighborhood suitability.


<img width="1453" height="843" alt="Screenshot 2026-12-08 at 2 48 27 AM" src="https://github.com/user-attachments/assets/b69800a6-e730-4b32-acbc-1698293e8357" />

