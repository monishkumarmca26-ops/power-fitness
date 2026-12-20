# Power Fitness

<p align="center"><strong>A complete gym website, member dashboard, and staff operations portal.</strong></p>

**Stack:** HTML, CSS, JavaScript, Python 3.11+, and SQLite. The app runs locally; there is no hosted demo yet.

## Explore

- [Public gym website](frontend/index.html)
- [Member sign-in and registration](frontend/login.html)
- [Member dashboard](frontend/member-login.html)
- [Staff portal](frontend/admin-login.html)
- [Frontend folder](frontend/)
- [Database schema](Power_Fitness_ER_and_Relational_Schema.docx)

## Start locally

On Windows, install Python 3.11+ and double-click [start-gym.bat](start-gym.bat). Then visit [http://127.0.0.1:8000](http://127.0.0.1:8000).

Other platforms: run python3 backend/server.py from the repository root. On Windows, run python backend/server.py. Forms and portals require the server. Opening frontend/index.html directly previews only the static design.

## Features

- English, Kannada, and Malayalam; light and dark themes; responsive navigation.
- Gym, equipment, training, coaches, memberships, contact, and FAQ.
- Member registration, staff approval, memberships, attendance, training assignments, and progress records.
- Staff workflows for members, renewals, payment records, attendance, enquiries, and coaches.
- Administrator-managed accounts, roles, permissions, and audit history.

Payment entries are records only; no charge is processed.

## Tests

Run python -m unittest discover -s backend -p "test_*.py". GitHub Actions runs on Python 3.11 through 3.14.

## Security and limits

Passwords use PBKDF2-HMAC-SHA256 hashes; session tokens use SHA-256 hashes. The local database may contain private information. Never commit it, exports, credentials, tokens, or real member data.

This project binds to localhost and is not a production deployment. It has no HTTPS hosting, payment gateway, email delivery, or background scheduler. GitHub source hosting alone does not run the website or backend.

## Project guidance

- [Contribution guide](CONTRIBUTING.md)
- [Security guide](SECURITY.md)
