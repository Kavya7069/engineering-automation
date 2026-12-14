# Engineering Workflow Automation Tool

A full-stack engineering workflow automation application built with **Python, FastAPI, and JavaScript**. It provides a web-based dashboard to execute common engineering tasks such as CSV processing, data format conversion, external API integration, and automated report generation.

The application uses a modular backend architecture with dedicated workflow handlers, asynchronous execution, and centralized error handling.

## Overview

Engineering teams frequently work with structured data, file transformations, external APIs, and reports. This project brings these operations together through a single interface.

Users can select a workflow, provide the required input, execute the operation, and view the output directly through the dashboard.

## Key Features

### 1. CSV Data Processing
- Upload CSV files through the web interface.
- Validate CSV structure and identify empty cells.
- Generate summaries containing record counts, columns, and sample rows.
- Transform CSV records by adding row numbers and field counts.

### 2. File Format Conversion
Convert structured data between:
- JSON
- XML
- CSV

The conversion workflow parses the source format, transforms the data, and generates the requested target format.

### 3. External API Integration
- Make external HTTP requests using GET, POST, and PUT methods.
- Support query parameters and JSON request payloads.
- Process JSON and text responses.
- Handle request failures, timeouts, and unsuccessful HTTP responses.

### 4. Automated Report Generation
Generate reports in three formats:
- HTML
- JSON
- Markdown

Reports include the supplied title, data, and generation timestamp.

### 5. Workflow Execution Engine
- Centralized workflow execution through a reusable engine.
- Asynchronous execution of workflow handlers.
- Execution status tracking.
- In-memory execution history for the latest 100 workflow executions.
- Logging and centralized exception handling.

### 6. Interactive Web Dashboard
- Simple interface for selecting and executing workflows.
- Input forms for each workflow.
- Loading indicators and execution status messages.
- Output panel displaying workflow results.
- Frontend execution history.

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Frontend | HTML, CSS, JavaScript |
| HTTP Client | HTTPX |
| Data Validation | Pydantic |
| File Handling | aiofiles |
| Configuration | Pydantic Settings, python-dotenv |
| API Documentation | Swagger UI / OpenAPI |

## Architecture

The application follows a modular structure that separates API routing, workflow orchestration, individual workflow implementations, and supporting services.

```text
Frontend Dashboard
       |
       | HTTP Requests
       v
FastAPI REST API
       |
       v
Workflow Execution Engine
       |
       +----------------------+
       |          |           |
       v          v           v
     CSV       File         External
  Processing  Conversion   API Integration
       |
       +----------------------+
                  |
                  v
          Report Generation
                  |
                  v
          Workflow Results
                  |
                  v
          Dashboard Output
```

## Project Structure

```text
engineering-automation/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── routes/
│   │   │       ├── health.py
│   │   │       └── workflows.py
│   │   │
│   │   ├── core/
│   │   │   ├── errors.py
│   │   │   └── logging.py
│   │   │
│   │   ├── schemas/
│   │   │   └── common.py
│   │   │
│   │   ├── services/
│   │   │   ├── report_service.py
│   │   │   └── storage_servie.py
│   │   │
│   │   ├── workflows/
│   │   │   ├── definitions/
│   │   │   │   ├── api_integration.py
│   │   │   │   ├── csv_processing.py
│   │   │   │   ├── file_conversion.py
│   │   │   │   └── report_generation.py
│   │   │   │
│   │   │   ├── engine.py
│   │   │   └── models.py
│   │   │
│   │   ├── config.py
│   │   ├── dependencies.py
│   │   └── main.py
│   │
│   ├── requirements.txt
│   └── run.py
│
├── frontend/
│   ├── assets/
│   │   ├── css/
│   │   │   └── styles.css
│   │   └── js/
│   │       ├── api.js
│   │       └── workflows.js
│   │
│   └── index.html
│
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- pip
- A modern web browser
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Kavya7069/engineering-automation.git
cd engineering-automation
```

### 2. Navigate to the Backend

```bash
cd backend
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Start the Backend Server

From the `backend` directory:

```bash
uvicorn app.main:app --reload
```

The backend will start at:

```text
http://localhost:8000
```

### 6. Open the Frontend

Open `frontend/index.html` in your browser.

The dashboard communicates with the FastAPI backend at `http://localhost:8000/api`.

### 7. Explore API Documentation

FastAPI automatically generates interactive API documentation.

Open:

```text
http://localhost:8000/docs
```

You can inspect endpoints, provide request parameters, and execute API calls directly through Swagger UI.

## API Endpoints

All workflow endpoints are available under `/api`.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check backend health |
| POST | `/workflows/csv-processing` | Upload and process CSV files |
| POST | `/workflows/file-conversion` | Convert between JSON, XML, and CSV |
| POST | `/workflows/api-integration` | Execute external API requests |
| POST | `/workflows/report-generation` | Generate HTML, JSON, or Markdown reports |
| GET | `/workflows/history` | Retrieve backend workflow execution history |

### Example: File Conversion

**Request**

```http
POST /api/workflows/file-conversion
Content-Type: application/json
```

```json
{
  "source_format": "json",
  "target_format": "xml",
  "data": "{\"name\": \"Engineering\", \"type\": \"Automation\"}"
}
```

**Example response structure**

```json
{
  "status": "success",
  "message": "Workflow 'file-conversion' completed successfully",
  "data": {
    "source_format": "json",
    "target_format": "xml",
    "conversion_status": "success"
  },
  "timestamp": "..."
}
```

## Engineering Concepts Demonstrated

This project demonstrates practical implementation of:

- RESTful API development using FastAPI.
- Modular backend architecture and separation of concerns.
- Asynchronous programming with Python.
- Workflow orchestration and reusable execution handlers.
- Structured data processing and format transformation.
- External API communication using HTTPX.
- Request validation using Pydantic.
- Centralized exception handling and application logging.
- Frontend-to-backend integration using JavaScript Fetch API.
- Configuration management using environment-based settings.

## Future Enhancements

- Persistent storage for workflow execution history.
- Background task processing for long-running workflows.
- Authentication and authorization.
- Automated unit and integration testing.
- Docker-based deployment.
- Configurable workflow pipelines and additional workflow types.

## Author

**Kavya K**

[GitHub Profile](https://github.com/Kavya7069)
