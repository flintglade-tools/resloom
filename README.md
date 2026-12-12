# Resloom

Resloom helps research groups track grants, deadlines and bookings in one place. When a report is due, you can edit a draft beside the records it draws from and export it as Markdown or PDF.

The app runs locally in Streamlit and stores the group's records in a single SQLite file. Anyone who can open the app on that computer can read and change every record. There is no sign-in.

## Run Resloom

With Python 3.11 or newer, run these commands from the repository root.

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/streamlit run app.py
```

Open [Resloom](http://127.0.0.1:8501). The first run creates a demo group with three projects, along with deadlines, resources and bookings. The database is `data/resloom.db`. Set `RESLOOM_DB` before starting the app to use a different file.

### Run with Docker

From the repository root, start the container with Docker Compose.

```bash
docker compose up -d --build
```

The container runs as an unprivileged user, stores its database in the `resloom-data` volume and publishes the app at the same local address.

## Work with group records

### Projects and grants

Record the sponsor, grant number, dates and budget for each project. Add expenditures by category to see how much you've spent, the percentage used and what remains. You can also record status changes, add notes and links, and import or export CSV files.

### Deadlines

The monthly calendar and overdue list cover ethics reviews (IRB and IACUC), safety, biosafety and export controls. You can change several statuses at once. If you snooze a deadline, alerts use the new date.

### Equipment and rooms

Book equipment, rooms and facilities once or weekly. Resloom checks the entire series for conflicts and maintenance blackouts before saving any booking. If one date conflicts, the series stays unsaved and you can review alternative times.

Track pending and confirmed bookings separately and check how much each resource was used over the past 30 days.

### Reports and exports

Start a progress, annual, compliance or resource report from the group's records. Resloom keeps versions of each draft. To generate narrative text through a local [Ollama](https://ollama.com) server at `localhost:11434`, enable that option for the individual report. The option is off by default.

Search across projects, deadlines, resources and bookings. Export selected data as CSV or take a full JSON snapshot. A ZIP export includes all CSV files, the snapshot and a sample report.

## Access and storage

By default Resloom listens on `127.0.0.1`. It accepts requests addressed to `127.0.0.1`, `localhost` or `[::1]`. CSV exports put an apostrophe before cells beginning with `=`, `+`, `-` or `@` so spreadsheets read them as text.

[The Streamlit interface](app.py) calls [services](resloom/services.py) for conflict checks, deadline rules, reports and data exchange. [Storage](resloom/storage.py) keeps one SQLite table per record type. Each row contains JSON validated against its [Pydantic model](resloom/models.py).

## Run the tests

After creating the virtual environment, run these commands from the repository root.

```bash
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/python -m pytest
```

## License

Resloom uses the [MIT License](LICENSE).
