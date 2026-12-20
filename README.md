# Power Fitness

<p align="center"><img src="frontend/assests/gym-floor.webp" alt="Strength equipment at Power Fitness" width="900"></p>

<p align="center"><strong>A complete gym website, member dashboard, and staff operations portal.</strong></p>

Power Fitness is a portfolio project for a local gym in Chavakkad, Kerala. It combines a photo-led public website with member registration, staff approval, memberships, attendance, training assignments, and progress records.

**Stack:** HTML, CSS, JavaScript, Python 3.11+, and SQLite. No third-party packages are required. There is no hosted demo yet; the backend is for local development and demonstration.

## Explore

- Public gym website: frontend/index.html
- Member registration and sign-in: frontend/login.html
- Member dashboard: frontend/member-login.html
- Staff portal: frontend/admin-login.html (or /admin on the local server)
- Data model: [ER and relational schema](Power_Fitness_ER_and_Relational_Schema.docx)

## Features

- Gym, equipment, training, coaches, memberships, contact, and FAQ sections.
- English, Kannada, and Malayalam; light and dark themes; responsive navigation.
- Photo gallery, training filters, goal matcher, membership plans in INR, and enquiry forms.
- Member registration with staff approval, membership history, attendance, training, and progress views.
- Staff workflows for members, renewals, payment records, attendance, enquiries, and coach profiles.
- Administrator-managed staff accounts, roles, permissions, and audit history.
- Permission-gated CSV export with spreadsheet formula-injection protection.

Payment entries are records only; no charge is processed.

## Start locally

On Windows, install Python 3.11+ and double-click start-gym.bat. Then open http://127.0.0.1:8000.

Other platforms: from the project root run python3 backend/server.py (Windows: python backend/server.py), then open the same address. Keep the server running while using the app. Opening frontend/index.html directly previews the design, but forms and account workflows need the server.

The first start creates a local database and prints a bootstrap staff token in the server window. Keep it private; use it to create the first staff account.

## Tests

Run: python -m unittest discover -s backend -p "test_*.py"

GitHub Actions runs the suite on Python 3.11, 3.12, 3.13, and 3.14.

## Architecture

```mermaid
flowchart LR
  Browser[Visitor, member, or staff] <-->|HTTP and JSON| Server[Python server]
  Server --> Frontend[HTML, CSS, and JavaScript]
  Server --> Database[(Local SQLite)]
```

The server serves the frontend and JSON API from the same origin. The database is created at backend/data/power_fitness.sqlite3 and is excluded from Git.

## Security and limits

Passwords are stored as PBKDF2-HMAC-SHA256 hashes; session tokens as SHA-256 hashes. Sessions expire, sensitive routes are rate-limited, and security headers are applied. Never commit the local database, exports, credentials, tokens, or real member data.

This project binds to localhost and is not a production deployment. It has no HTTPS hosting, payment gateway, email delivery, or background scheduler. Before putting real member information online, use a production server and review privacy, retention, access, backups, and monitoring. GitHub hosting alone does not run the website or backend.

## Project layout

- backend/server.py: HTTP server, API, authentication, and database
- backend/test_server.py: backend tests
- frontend/: public site, portals, styles, scripts, and assets
- .github/: CI workflow and contribution templates
- CONTRIBUTING.md and SECURITY.md: project guidance
- start-gym.bat: Windows startup helper

The existing asset directory is spelled assests; its paths are kept consistent. Built for Power Fitness, Chavakkad, with supplied branding, photography, and coach profiles.
