# Django Geospatial Mapping

A full-stack GIS prototype for exploring country and state boundaries and geographic metadata using Django, SQLite, Leaflet and OpenStreetMap. The bundled boundary datasets cover India and Bangladesh.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB)
![Django](https://img.shields.io/badge/Django-5.0.3-092E20)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900)
![License](https://img.shields.io/badge/License-GPL--3.0-blue)

## Implemented features

- Database-driven country and state selection with hierarchical multi-select filters.
- Country and state GeoJSON overlays with distinct styling and automatic bounds adjustment.
- Interactive geographic popups and information tables containing country, capital, population and state metadata.
- Django Admin for managing countries, states, branches and spreadsheet uploads.
- Bulk data import logic for CSV and XLSX files using pandas; ODS support requires an additional dependency.
- Responsive mapping interface, settings and information panels, and selection notifications.

## Architecture

```mermaid
flowchart LR
    A[Leaflet map and jQuery UI] -->|GET /getdata| B[Django views]
    B --> C[Django ORM]
    C --> D[(SQLite)]
    E[Django Admin] --> C
    F[CSV or Excel upload] --> G[Pandas importer]
    G --> C
    H[Local GeoJSON] --> A
    I[OpenStreetMap tiles] --> A
```

### Data model

```mermaid
erDiagram
    COUNTRY ||--o{ STATE : contains
    COUNTRY ||--o{ BRANCH : contains
    STATE ||--o{ BRANCH : contains
    COUNTRY {
        string name
        string capital
        int population
        int states
    }
    STATE {
        string name
        int population
    }
    BRANCH {
        string name
        int sales
        date date
        float latitude
        float longitude
    }
```

The separate AddBulkData model stores uploaded files and their import category.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Backend | Python, Django 5.0.3 |
| Database | SQLite, Django ORM |
| Data ingestion | pandas, openpyxl |
| Frontend | Django templates, HTML, CSS, JavaScript, jQuery, Bootstrap |
| Mapping | Leaflet 1.9.4, OpenStreetMap, GeoJSON |

## Getting started

Use Python 3.10 or 3.11 with a virtual environment.

```bash
git clone https://github.com/yashxag/Mapping-Application.git
cd Mapping-Application
python -m venv .venv
```

Activate the environment: on Windows PowerShell use `.venv\Scripts\Activate.ps1`; on Linux or macOS use `source .venv/bin/activate`.

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/ for the map or http://127.0.0.1:8000/admin/ for data management. Before deployment replace development secrets and configuration, review the bundled database for sensitive records, and preferably initialize a clean local database after backing up the original. Populate country and state records matching the bundled GeoJSON names. Internet access is needed for CDN dependencies and map tiles.

## API

| Method | Route | Purpose |
| --- | --- | --- |
| GET | / | Render mapping interface |
| GET | /getdata | Return country and state metadata as JSON |
| GET | /admin/ | Django administration interface |

The branch filtering view is incomplete: it is not registered in URL configuration and does not return a response.

## Repository structure

```text
Mapping-Application/
├── home/
│   ├── models.py       # Relational models and import logic
│   ├── admin.py        # Django Admin configuration
│   ├── views.py        # Template and JSON views
│   ├── urls.py
│   └── migrations/
├── webmap/             # Django settings and URL configuration
├── templates/
│   └── index.html      # Mapping interface
├── static/
│   ├── data/          # India and Bangladesh boundary datasets
│   ├── script.js      # Map rendering and filter logic
│   └── style.css
├── manage.py
├── requirements.txt
└── LICENSE
```

## Current limitations

- Branch month/year filters are present, but the API and marker rendering are unfinished.
- Routing is disabled; map and data download buttons are placeholders.
- Branch spreadsheet import does not supply the required date field. Imports need validation, transaction handling and duplicate protection.
- ODS parsing requires odfpy, which is not listed in requirements.txt.
- Country lookup in JavaScript assumes contiguous database IDs and state matching relies on names; robust ID-based mapping is preferable.
- Some marker assets referenced by the template are absent.
- Development settings, committed SQLite data and Python bytecode files should be reviewed before publication or deployment. Rotate any exposed secrets and avoid committing private data.
- Automated application tests are not included. Verify geographic data provenance and redistribution rights before reuse.

## Related project

[India Geospatial Mapping](https://github.com/yashxag/india-geospatial-mapping) is a separate lightweight HTML/JavaScript and PHP mapping prototype focused on Indian state overlays and map image export. This Django project adds relational data management, geographic metadata and a broader mapping interface. It does not yet reproduce the other project's map image export.

## License

Licensed under [GPL-3.0](LICENSE). OpenStreetMap tiles and data are attributed to [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Verify the separate terms applicable to bundled geographic datasets and other assets.
