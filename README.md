# Student Search — Flask + MySQL

This is a lightweight, read-only local web application built with Flask and PyMySQL to query a configurable MySQL student table (`alumnos`) over a local network. It provides a secure interface for searching student records while enforcing strict input validation and database security practices.

## Tech Stack
- Python 3
- Flask 3.1 (`Flask==3.1.3`)
- PyMySQL (`PyMySQL==1.2.3`)
- MySQL
- HTML/CSS

## Key Features
- Parameterized MySQL search queries (`%s`) preventing SQL injection (`db.py`).
- Strict regex identifier validation (`^[a-zA-Z0-9_]+$`) for table and column lookups via `INFORMATION_SCHEMA`.
- HTML escaping (`html.escape`) on reflected search terms and custom `404`/`500` error handlers without exposing tracebacks (`app.py`).
- Web search UI (`/` and `/buscar`) plus JSON search endpoint (`GET /api/buscar?q=<term>`).
- Environment-based configuration via `.env` loaded with the Python standard library (`config.py`, `FLASK_DEBUG=False` by default).

## Project Structure
- `app.py`: Main application logic and routing.
- `config.py`: Environment variable management.
- `db.py`: Database connection and query execution.
- `inspeccionar_bd.py`: Schema validation utilities.
- `templates/index.html`: Frontend search interface.
- `static/css/style.css`: Application styling.
- `requirements.txt`: Dependency list.
- `.env.example`: Configuration template.

## Running Locally
1. `cp .env.example .env` and fill in your local MySQL credentials (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_TABLA_ALUMNOS`, `SECRET_KEY`).
2. Create a virtual environment and install dependencies (`python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`).
3. Run the server (`python app.py`) and open `http://localhost:5000`.
