# Day 7: Pushing & Deploying Images with Docker Hub

In this challenge, I packaged a multi-container **Python + MySQL** web application into a custom Docker image, published it to **Docker Hub** with semantic versioning (`latest` and `v1.0`), and updated Docker Compose to deploy directly from the cloud registry rather than building locally.

- **Docker Hub Repository:** [`chepkorir4/my-python-app`](https://docker.com)
- **Available Tags:** `latest`, `v1.0`

---

## Project Architecture & Stack

- **Web App (`app`):** Python 3.11 (`python:3.11-slim`) running `app.py` on port `5000`
- **Database (`database`):** MySQL 8.0 (`mysql:8.0`) persisted via a named volume (`day5_db-data`)
- **Network:** Custom bridge network (`day5_default`) enabling service-name resolution between the app and database

### Repository Files
```text
.
├── app.py                  # Python web application connecting to MySQL
├── requirements.txt        # Python dependencies
├── Dockerfile              # Image build instructions (python:3.11-slim)
├── docker-compose.yml      # Multi-container orchestration pulling from Docker Hub
├── screenshots/            # Step-by-step execution screenshots (01 - 07)
└── README.md               # Challenge documentation & reflections
```

---

## Quick Start (Run Without Local Source Code)

Anyone can pull and run this image directly from Docker Hub without cloning the source code or building a `Dockerfile`:

```bash
# Pull the versioned image directly
docker pull chepkorir4/my-python-app:v1.0

# Or start the full Python + MySQL stack via Docker Compose
docker compose up -d
```

Once running, open **`http://localhost:5000`** in your browser to verify the MySQL connection.

---

## Workflow & Commands Used

1. **Build and tag the image under my Docker Hub namespace:**
   ```bash
   docker build -t chepkorir4/my-python-app:latest .
   ```
2. **Push to Docker Hub & test pulling from scratch:**
   ```bash
   docker push chepkorir4/my-python-app:latest
   docker rmi chepkorir4/my-python-app:latest
   docker pull chepkorir4/my-python-app:latest
   ```
3. **Create and push a versioned release (`v1.0`):**
   ```bash
   docker tag chepkorir4/my-python-app:latest chepkorir4/my-python-app:v1.0
   docker push chepkorir4/my-python-app:v1.0
   ```
4. **Validate Compose config & deploy from Docker Hub:**
   ```bash
   docker compose config
   docker compose down
   docker rmi chepkorir4/my-python-app:v1.0 chepkorir4/my-python-app:latest
   docker compose up -d
   docker compose ps
   ```

---

## Reflections & Key Takeaways

Until today, every image I used came from Docker Hub, so pushing my own felt like a big step. Docker Hub is a cloud registry—basically GitHub for images. I logged in, built my Python app as `chepkorir4/my-python-app`, and pushed it so anyone can pull it with one command.

### Mistakes & Troubleshooting
- **Namespace mismatch:** First I built the image with a placeholder username, which would have failed to push because I didn't own that namespace. Rebuilding with `chepkorir4/my-python-app` resolved it.
- **Network timeout:** Later my pull failed with a TLS handshake timeout due to a slow network connection; retrying fixed it.
- **YAML indentation:** My `docker-compose.yml` broke after switching to `image:` because of a small indentation slip on line 6, and `docker compose config` pointed me straight to the exact line.

### What Clicked
- **Image layers:** Images are made of layers, so Docker only uploads what changed—when pushing `v1.0`, every layer reported `Layer already exists`.
- **Tags vs. Images:** `docker tag` doesn't create a new image; both `latest` and `v1.0` share the exact same Image ID (`bdcc7211b9b7`). Versioning matters in production because `latest` keeps moving.
- **Decoupled deployments:** The best part was switching Compose from `build:` to `image:`. Whoever deploys my app doesn't need my code or `Dockerfile`—just the image name.

---

## Screenshots

| Step | Screenshot |
| :--- | :--- |
| **1. Docker Hub Account** | ![Docker Hub Home](screenshots/01-docker-hub-home.png) |
| **2. Published Repository** | ![Docker Hub Repo](screenshots/02-docker-hub-repo.png) |
| **3. Local Image Build** | ![Build Image](screenshots/03-build-image.png) |
| **4. Push, Remove & Pull** | ![Push Remove Pull](screenshots/04-push-remove-pull.png) |
| **5. Tag `v1.0` & Compose Lint** | ![Tag and Config](screenshots/05-tag-version-and-compose-error.png) |
| **6. Deploy Stack from Hub** | ![Compose Up](screenshots/06-compose-up-from-hub.png) |
| **7. Live App Verification** | ![Browser Output](screenshots/07-app-browser-verification.png) |
