# Megamp – Battery Warranty Claims Dashboard

A responsive and interactive **Battery Warranty Claims Management Dashboard** developed as part of the **Megamp Software Internship Technical Assignment**.

The dashboard provides a centralized interface to monitor, search, filter, and manage battery warranty claims through different processing stages.

## Project Deliverables

| File | Description |
|---|---|
| `index.html` | Complete frontend dashboard |
| `proposal.pdf` | Backend architecture and database proposal |
| `notes.txt` | Technical notes, future improvements, and AI tool usage |

## Key Features

- **Dashboard Overview:** Displays summary cards for Total, New, Inspection, Approved, and Rejected claims.
- **Sample Claim Records:** Includes 15 fictional battery warranty claims with claim numbers, serial numbers, models, cities, dates, and statuses.
- **Search and Filter:** Search claims by claim number or serial number and filter by claim status.
- **Claim Status Management:** Supports the workflow New → Inspection → Approved or Rejected.
- **Claim Details:** View individual claim information with a visual workflow progress tracker.
- **Reports and Insights:** Provides a summary of claim statuses and distribution.
- **CSV Export:** Export claim records for reporting and analysis.
- **Data Persistence:** Uses browser localStorage to retain changes between page refreshes.
- **Settings:** Includes dark mode, compact table view, animation preferences, and demo data reset.
- **Responsive Interface:** Designed for desktop, tablet, and mobile devices.

## Technology Stack

**Frontend**
- HTML5
- CSS3
- Vanilla JavaScript

**Data Storage**
- Browser localStorage

**Proposed Backend Architecture**
- Python FastAPI REST API
- PostgreSQL Database
- Microsoft Azure App Service

## How to Run

1. Clone or download this repository.
2. Open the project folder.
3. Locate the `index.html` file.
4. Double-click `index.html` to open the dashboard in your web browser.

No additional installation or build tools are required.

## Future Enhancements

- Integrate a REST API and PostgreSQL database.
- Implement secure user authentication and role-based access.
- Enable new claim registration and document uploads.
- Introduce advanced reporting and notification features.
- Deploy the application to a cloud platform.

---

**Project:** Battery Warranty Claims Dashboard  
**Organization:** Megamp  
**Purpose:** Software Internship Technical Assignment
