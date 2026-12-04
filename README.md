# Flask + MySQL with Docker Compose

A small Python (Flask) web app that connects to a MySQL database. Each part runs in its own Docker container, and Docker Compose starts them together.

```
Browser -> Flask container (port 5000) -> MySQL container
```

When it works, the page at `http://localhost:5000` shows **"Connected to MySQL successfully!"**

<img width="907" height="460" alt="Flask app connected to MySQL" src="https://github.com/user-attachments/assets/1fa4d32e-9ccd-481f-945e-4e70c9c97fed" />


## Project structure

```
Day5
├── app.py               # Flask app that queries MySQL
├── requirements.txt     # Python dependencies
├── Dockerfile           # Recipe for building the app image
├── docker-compose.yml   # Defines the app and database services
└── README.md
```

## Run it

```bash
docker compose up -d --build
```

Then open http://localhost:5000

Check that both containers are running:

```bash
docker compose ps
```

## How it works

- **`requirements.txt`** pins `flask==3.0.0` and `mysql-connector-python==8.3.0`, so builds are repeatable.
- **`app.py`** starts a Flask server on port 5000. The route `/` connects to MySQL, runs a simple query, and shows the result in the browser. Connection details come from environment variables (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`) read with `os.environ.get(...)`.
- **`Dockerfile`** builds the custom app image:
  - `FROM` picks the base image (`python:3.11-slim`)
  - `WORKDIR` sets the working folder inside the container
  - `COPY` copies files into the image
  - `RUN` runs a command at build time (`pip install`)
  - `EXPOSE` documents the port the app uses
  - `CMD` is the command that starts the app
- **`docker-compose.yml`** defines two services:
  - `app` is built from the Dockerfile (`build: .`), publishes port 5000, receives the database settings through `environment:`, and uses `depends_on` to start after the database.
  - `database` uses the official `mysql:8.0` image, creates the `mydb` database, and stores its data in a named volume.

## What I learned

- **`image:` vs `build:`**: `image:` downloads a ready-made image (MySQL). `build:` builds my own image from a Dockerfile (my Flask app).
- **Containers find each other by service name.** The app connects to the host `database`, which is the service name in the Compose file. Docker's built-in DNS (at `127.0.0.11`) turns that name into the container's current IP, so I never hardcode an IP address. `localhost` would not work, because inside a container it points back to that same container.
- **Layer caching**: the Dockerfile copies and installs `requirements.txt` before copying the rest of the code. When only `app.py` changes, Docker reuses the cached install layer, so rebuilds take seconds.
- **Port mapping**: in `ports: "5000:5000"`, the left side is the port on my machine and the right side is the port Flask listens on inside the container. Only the app is published; the database stays private on the Compose network.
- **Environment variables** keep configuration out of the code. The variable names in the app (`DB_HOST` and so on) are mine, while the MySQL variables (`MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`) are fixed by the official image. The two sides must match.
- **Named volumes vs bind mounts**: `db-data:/var/lib/mysql` is a named volume managed by Docker, which suits database files. `./:/app` would be a bind mount, which links a folder from my machine and is useful for live code editing.
- **`depends_on` controls start order only.** It does not wait for MySQL to be ready, which is why the app shows "Database not ready yet" if I load the page too early. Refreshing fixes it.
- **Errors are clues, not failures.**

## Clean up

- `docker compose stop` halts the containers but keeps them (they show as `Exited` and can be restarted).
- `docker compose down` removes the containers and the network, but keeps the named volume, so the data persists.
- `docker compose down -v` also deletes the volume and the data.

To confirm the volume survived:

```bash
docker volume ls
```

## Security note

The passwords in `docker-compose.yml` are for practice only. In a real project, secrets belong in a `.env` file that is excluded from git with `.gitignore`.
