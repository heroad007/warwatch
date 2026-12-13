# WarWatch — Global Conflict Intelligence & Impact Dashboard

WarWatch is a web-based conflict monitoring dashboard that brings together conflict-related news, country-level impact information, conflict briefings, a community discussion forum, and a geopolitical market-impact simulator in one interface.

The project was built as an academic web-engineering initiative to explore how public information, geospatial visualisation, server-side data retrieval, and interactive dashboards can be combined to make complex geopolitical events easier to explore.

> **Project status:** Academic prototype. Some sections use database-backed records or external news data, while the market panel is a simulation. See [Data scope and limitations](#data-scope-and-limitations).

<!-- Add a deployed URL when a PHP + MySQL-compatible deployment is available. -->

---

## What you can explore

### 1. Conflict dashboard
- Dashboard landing page with an interactive Vanta.js globe effect.
- Navigation to conflict briefings for the Russia–Ukraine war, the Sudanese civil war, and the Iran–Israel conflict.
- Summary cards and links to related news and the impact map.

### 2. Conflict impact map
- Country-level choropleth map built with **Leaflet.js** and GeoJSON country boundaries.
- Conflict records are retrieved from the MySQL `map_markers` table through a PHP endpoint.
- Countries with records are styled using the stored colour and expose a popup with the conflict name, country, status, and impact.
- The browser requests updated marker data every five seconds.

### 3. Conflict-related news feed
- Fetches up to six English-language articles matching war, military, or conflict search terms through the **GNews API**.
- A PHP endpoint retrieves the feed and returns JSON to the frontend.
- JavaScript renders article titles, source names, publication dates, descriptions, thumbnails, and links to the original articles.
- Displays a fallback message when the news service cannot be reached.

### 4. Geopolitical market-impact simulator
- Presents a selection of defence, energy, technology, shipping, and broad-market instruments, including Indian and international examples.
- Simulates small price movements in the browser and updates the displayed values periodically.
- Lets users select hypothetical scenarios—such as conflict escalation, supply disruption, or a ceasefire—and see rule-based illustrative outcomes.

### 5. User accounts and discussion forum
- PHP-based registration and login flow backed by MySQL.
- Session check before the forum is displayed.
- Logged-in users can submit messages; forum posts are stored in MySQL and displayed with username and timestamp.

### 6. Conflict briefings and project information
- Individual overview pages provide structured background information and image galleries for selected conflicts.
- An About page introduces the project and its development team.

---

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | PHP |
| Database | MySQL, accessed with PHP MySQLi |
| Mapping | Leaflet.js, GeoJSON, OpenStreetMap/CARTO tiles |
| News integration | GNews API, PHP `file_get_contents()`, Fetch API |
| Visual effects | Vanta.js, Three.js |
| Local development | XAMPP (Apache + MySQL) |

---

## How the application works

```text
Browser (HTML / CSS / JavaScript)
        |
        | Fetch requests
        v
PHP endpoints ----------------------> External GNews API
   |                                      |
   | MySQLi                               | JSON response
   v                                      v
MySQL database <-------------------- PHP returns JSON
   |
   +-- users          -> registration and login
   +-- messages       -> public discussion forum
   +-- map_markers    -> country-level conflict records

Frontend renders the news feed, forum content,
interactive map, and market simulation.
```

---

## Getting started locally

WarWatch contains PHP endpoints and MySQL-backed pages. It should be run through a PHP-capable local server such as XAMPP; opening the HTML files directly in a browser will not run the PHP functionality.

### Prerequisites

- [XAMPP](https://www.apachefriends.org/) or another Apache/PHP/MySQL environment
- A modern web browser
- A GNews API key for the news feed

### 1. Clone the repository

```bash
git clone https://github.com/heroad007/warwatch.git
cd warwatch
```

### 2. Place the project in the web server directory

For a standard Windows XAMPP installation, copy the project folder into:

```text
C:\xampp\htdocs\warwatch
```

Start **Apache** and **MySQL** from the XAMPP Control Panel.

### 3. Create the database

Open phpMyAdmin at `http://localhost/phpmyadmin`, create a database named `warwatch_db`, and run the following starter schema.

```sql
CREATE DATABASE IF NOT EXISTS warwatch_db;
USE warwatch_db;

CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE IF NOT EXISTS messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    message TEXT NOT NULL,
    post_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS map_markers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    country_code CHAR(3) NOT NULL,
    color VARCHAR(20) NOT NULL,
    war_name VARCHAR(255) NOT NULL,
    status VARCHAR(100) NOT NULL,
    impact TEXT NOT NULL
);
```

`map_markers.country_code` should contain the matching ISO 3166-1 alpha-3 country code used by the GeoJSON boundary data (for example, `UKR`). Add records for the countries you want to display on the map.

> The repository does not currently include a database dump or seed-data file. The SQL above provides the table structure expected by the PHP queries; the map will remain unpopulated until you insert marker records.

### 4. Configure the database connection

The current `db_connect.php` is configured for the default local XAMPP setup (`localhost`, MySQL user `root`, empty password, database `warwatch_db`). Update these values in `db_connect.php` if your local MySQL credentials differ.

### 5. Configure the news API

The news endpoint is `fetch_news.php`. Configure your own GNews API key there before using the news feed. Do not commit API keys or other credentials to GitHub; use environment-based configuration or a local, untracked configuration file for real deployments.

### 6. Open the application

Visit:

```text
http://localhost/warwatch/index.html
```

Use the navigation bar to open the News Headlines, Impact Map, Public Forum, About Us, and Market Analysis pages. Create an account before opening the discussion forum.

---

## Repository structure

```text
warwatch/
├── images/                   # Visual assets used across the interface
├── index.html                # Main dashboard
├── news.html                 # Live news feed page
├── map.html                  # Leaflet conflict impact map
├── stocks.html               # Geopolitical market simulator
├── forum.php                 # Session-protected discussion forum
├── about.html                # Project and team information
├── *_overview.html           # Selected conflict briefing pages
├── login.html                # Login form
├── signup.html               # Registration form
├── login_action.php          # Login handler
├── signup_action.php         # Registration handler
├── logout.php                # Logout handler
├── db_connect.php            # MySQL connection
├── fetch_news.php            # GNews API proxy
├── get_map_data.php          # MySQL map-marker JSON endpoint
├── get_status.php            # Status response endpoint
├── script.js                 # Frontend interactions and simulations
└── style.css                 # Shared styling
```

---

## Data scope and limitations

WarWatch is an academic prototype and should not be treated as an authoritative source of conflict intelligence, financial information, or investment advice.

- **News:** Article availability and freshness depend on the GNews service, its API limits, and network availability. Always consult the linked publisher for the original reporting.
- **Impact map:** Map styling is driven by records stored in the local `map_markers` table. The five-second refresh checks the database for changes; it does not independently verify or discover new conflict events.
- **Market panel:** Price changes are generated in browser-side JavaScript. Scenario outputs use fixed, rule-based multipliers; they are not live exchange quotes, a trained machine-learning model, or validated financial forecasts.
- **Dashboard statistics and briefings:** Treat displayed summary figures and editorial content as prototype content unless independently checked against current, reliable sources.
- **Deployment:** The application requires PHP and MySQL. A static-only host will not execute its PHP endpoints or database-backed features.

---

## Security and deployment notes

The current repository is a learning prototype, not a production-ready service. Before deploying it publicly or using real user accounts:

1. **Rotate exposed API credentials.** API-key strings are currently present in the source history. Revoke/rotate the affected GNews and Twelve Data credentials, then move secrets out of tracked source files. The Twelve Data key is not used by the current simulated quote-update flow.
2. **Hash passwords.** The present registration/login implementation stores and compares passwords directly. Replace this with PHP `password_hash()` and `password_verify()`.
3. **Use prepared SQL statements.** Apply parameterised queries to authentication, message submission, and other database operations.
4. **Harden sessions and forms.** Add secure session-cookie settings, CSRF protection, input validation, rate limiting, and appropriate output escaping.
5. **Use least-privilege database credentials.** Do not use the MySQL root account or an empty password in a deployed environment.
6. **Use HTTPS and server-side secrets.** Keep API keys and database credentials outside the public repository and web root.

---

## Potential next steps

- Add a versioned SQL schema and sample seed data.
- Add trusted source links, timestamps, and provenance for every map record and dashboard statistic.
- Replace the market simulation with a clearly labelled, rate-limited market-data integration, if required.
- Add automated tests for PHP endpoints and frontend data rendering.
- Improve authentication security and add role-based access controls.
- Add deployment documentation for a PHP + MySQL hosting environment.

---

## Disclaimer

WarWatch is an educational software project intended for demonstration and learning. It does not provide verified intelligence, professional geopolitical analysis, or financial advice. Users should independently verify information using reputable primary and secondary sources.
