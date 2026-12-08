# FHIR Clinical Patient Dashboard

## Project Overview

The FHIR Clinical Patient Dashboard is a Python application that retrieves, processes, and visualizes standardized healthcare data using HL7 FHIR R4.

It combines locally generated synthetic patient records with data retrieved from a public FHIR REST API. Users can explore patient demographics, documented clinical conditions, and chronological measurements typically found in electronic health record (EHR) systems.

The application uses patient references to link individual FHIR resources, illustrating how standardized healthcare data can be integrated across different sources.

Before displaying clinical measurements, the dashboard checks their plausibility and measurement units to identify potentially unreliable data.

## Key Features

- **Two data sources:** Locally generated synthetic FHIR R4 records and patient data retrieved from a public FHIR REST API.
- **Patient-specific data integration:** Links demographics, clinical conditions, and observations through FHIR patient references.
- **Interactive patient selection:** Allows users to select individual patients and explore their available clinical records.
- **Clinical data visualization:** Interactive Plotly charts with measurement selection, chronological display, and date-range filtering.
- **Data quality checks:** Identifies potentially implausible measurements and detects missing or inconsistent measurement units before visualization.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application logic and FHIR data processing |
| HL7 FHIR R4 | Standardized representation and exchange of healthcare data |
| Streamlit | Web application and interactive user interface |
| Pandas | Data extraction, transformation, filtering, and validation |
| Plotly | Interactive visualization of clinical observations |
| Requests | HTTP communication with the public FHIR REST API |
| Pytest | Automated unit testing of data validation functions |

## Architecture

The application separates data retrieval, processing, validation, and visualization into individual modules.

### Data Sources

The dashboard supports two sources of FHIR R4 data:

- Local synthetic patient records generated with Synthea and stored as JSON files.
- Patient records and associated clinical resources retrieved from the public HAPI FHIR R4 REST API.

### Data Processing

The application extracts FHIR resources and transforms them into structured Pandas DataFrames.

It handles three main FHIR resource types:

- `Patient` — demographic and identifying patient information.
- `Condition` — documented diagnoses and clinical conditions.
- `Observation` — clinical measurements and laboratory results.

Patient references link conditions and observations to the corresponding patient records.

### Application Components

| File | Responsibility |
|---|---|
| `app.py` | Streamlit interface, patient selection, filtering, and visualization |
| `fhir_api.py` | Retrieval of FHIR resources through REST API requests |
| `fhir_processing.py` | Resource extraction, data transformation, and validation |
| `data/patient_file_1.json` | Local synthetic FHIR data |
| `tests/test_fhir_processing.py` | Automated unit tests |

### Data Flow

1. Retrieve FHIR resources from local JSON files or the public REST API.
2. Extract and transform Patient, Condition, and Observation resources.
3. Link clinical resources through patient references.
4. Check data quality and measurement plausibility.
5. Display patient-specific information and interactive charts.

## Clinical Data Validation

The dashboard checks clinical observations before visualization to identify potentially unreliable measurements.

The current validation logic detects missing numerical values, checks measurements against parameter-specific plausibility thresholds, and identifies missing or inconsistent measurement units. It then classifies measurements according to predefined validation rules.

Passing a plausibility check does not mean that a measurement is clinically normal or medically appropriate. These checks address basic data quality and do not replace clinical assessment.

The dashboard is an educational prototype and is not intended for clinical decision-making.

## Installation and Usage

### Prerequisites

- Python 3.10 or newer
- Internet connection when using the public FHIR REST API

### 1. Clone the Repository

```bash
git clone https://github.com/<YOUR_USERNAME>/<YOUR_REPOSITORY>.git
cd <YOUR_REPOSITORY>
```

Replace the placeholders with your GitHub username and repository name.

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment:

**macOS / Linux**

```bash
source .venv/bin/activate
```

**Windows**

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

To run the automated tests, install Pytest:

```bash
python -m pip install pytest
```

### 4. Launch the Dashboard

```bash
streamlit run app.py
```

Streamlit will provide a local URL, typically:

`http://localhost:8501`

### 5. Explore the Application

Select one of the two available data sources:

- **Local Synthea Data:** Load synthetic patient records stored in the repository.
- **FHIR REST API:** Retrieve available patient records and associated clinical resources from the public HAPI FHIR server.

Once a patient is selected, the dashboard displays demographic information, documented conditions, and available clinical observations.

Use the measurement filters, date-range selection, and interactive charts to explore changes in clinical measurements over time.

## Testing

The project uses Pytest to test selected data validation functions.

The current test suite covers two scenarios:

- **Heart rate plausibility:** Checks whether measurements within the configured boundaries are accepted and out-of-range values are flagged.
- **Missing values:** Checks whether the validation logic correctly classifies missing numerical measurements as invalid.

Run the tests from the project root directory:

```bash
python -m pytest -v
```

Both tests passed during local development.

The current test suite covers selected validation scenarios only. It does not provide comprehensive clinical or integration testing.

## Limitations and Future Improvements

### Current Limitations

The application retrieves external data from the public HAPI FHIR test server. The availability, completeness, and consistency of these records may vary.

The current API implementation requests five patients and up to five observations and five conditions per selected patient. It does not yet support FHIR pagination, which limits the amount of data retrieved.

Data validation relies on predefined plausibility thresholds and measurement-unit checks. These rules address basic data quality but do not provide comprehensive clinical validation.

Automated test coverage remains limited to selected measurement validation scenarios. The application does not connect to a production EHR system or a live clinical environment.

### Potential Future Improvements

Future development could extend the current implementation in several areas:

- Implement FHIR pagination to retrieve larger datasets.
- Add support for standardized clinical terminologies, including LOINC and SNOMED CT.
- Expand automated unit and integration testing.
- Improve the handling of different FHIR Observation value types.
- Introduce additional data quality metrics and validation reports.
- Explore the use of processed FHIR data in clinical analytics and machine learning workflows.

## Data Privacy and Intended Use

I developed this project for educational purposes and technical demonstration. The local dataset contains synthetic patient records generated with Synthea. The API integration uses a public FHIR test server. Users should not upload real patient-identifiable information to the application or submit such information to the public test server.

**This dashboard is not a certified medical device and must not be used for diagnosis, treatment decisions, or direct patient care.**
