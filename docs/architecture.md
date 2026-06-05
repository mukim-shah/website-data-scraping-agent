# System Architecture

## High-Level Architecture

```text
Start Workflow
      │
      ▼
HTTP Request
      │
      ▼
Extract Exhibitor Links
      │
      ▼
Loop Through Exhibitors
      │
      ▼
Fetch Detail Page
      │
      ▼
Extract Company Data
      │
      ▼
Google Sheets
```

---

## Components

### Start Workflow

Initiates the scraping process.

### HTTP Request

Fetches website content.

### Extract Exhibitor Links

Collects all available exhibitor URLs.

### Loop Through Exhibitors

Processes each company individually.

### Fetch Detail Page

Retrieves company-specific pages.

### Extract Company Data

Parses and structures relevant information.

### Google Sheets

Stores extracted information.
