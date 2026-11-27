# dummy-credit-authz-infra

## Overview
This repository contains **only the OpenFGA authorization infrastructure** for the Dummy Credit project. It includes the OpenFGA model, configuration files, Docker compose definitions and the environment settings required to run the authorization service locally or in a containerised environment.

---

## Repository layout
```
├─ .gitignore           # Standard Java/Gradle ignores + .env
├─ .env                 # Local development secrets (not version‑controlled)
├─ docker-compose.yml   # Starts OpenFGA and the migration container
├─ openfga/             # OpenFGA model files
│   ├─ authorization-model.fga
│   ├─ authorization-model.json
│   └─ README.md         # Explanation of the model
├─ LICENSE
└─ README.md            # THIS FILE
```

---

## Prerequisites
- **Docker Desktop** (or Docker Engine) with `docker compose` support
- **PowerShell** (Windows) or any Bash‑compatible shell
- A **Supabase PostgreSQL** instance (or any PostgreSQL compatible server) for the OpenFGA datastore
- An `.env` file with the connection details (see **Configuration** below)

---

## Configuration
Create a file `B:/_DEV-1129_/Workspace_Antigravity/dummy-credit-authz-infra/.env` (it is already copied from the main project) with the following variables:
```properties
# OpenFGA datastore (PostgreSQL)
SUPABASE_HOST=your-supabase-host
SUPABASE_PORT=5432
SUPABASE_DB=postgres
SUPABASE_USER=your‑user
SUPABASE_PASSWORD=your‑password

# OpenFGA service URLs (used by the Docker compose file)
OPENFGA_API_URL=http://localhost:8080
OPENFGA_STORE_NAME=Dummy Credit Authorization Models
```
> **NOTE**: Never commit `.env` to the repository – it is listed in `.gitignore`.

---

## Running locally
1. **Start the services**
   ```powershell
   cd B:/_DEV-1129_/Workspace_Antigravity/dummy-credit-authz-infra
   docker compose up -d
   
   cd ruta-project -- logs de migraciones
   docker compose -f ./docker-compose.yml logs openfga-migrate --no-color --tail 30
   ```
   This will launch two containers:
   - `openfga-migrate` – runs the OpenFGA migration against the PostgreSQL store.
   - `openfga` – the OpenFGA HTTP/gRPC server listening on ports **8080** (HTTP) and **8081** (gRPC).

2. **Verify the health of OpenFGA**
   ```powershell
   curl http://localhost:8080/healthz
   ```
   Expected output: `{ "status": "ok" }`

3. **Load the authorization model** (only required the first time or after model changes)
   ```powershell
   # Install the OpenFGA CLI if you don't have it
   curl -L -o fga https://github.com/openfga/sdk/releases/download/v1.8.6/fga-windows-amd64.exe
   chmod +x fga
   ./fga model import --file openfga/authorization-model.fga --store-name "$env:OPENFGA_STORE_NAME"
   ```
   The CLI will create the store if it does not exist and upload the model.

4. **Optional: add initial tuples** (e.g., the three advisors and a supervisor). Use the CLI or the API.
   ```powershell
   ./fga tuple write user:asesor1 creator credit_request:example-id
   ./fga tuple write user:supervisor1 supervisor team:team1
   # … add the rest according to your needs
   ```

5. **Stop the services** when you are done:
   ```powershell
   docker compose down
   ```

---

## Building and pushing Docker images (advanced)
The repository does **not** contain a custom Dockerfile because OpenFGA is distributed as an official image (`openfga/openfga`). If you need a custom image (for example, to embed the model files), follow these steps:

1. **Create a Dockerfile** in the repository root (example):
   ```Dockerfile
   FROM openfga/openfga:v1.8.6
   COPY openfga/authorization-model.fga /etc/openfga/authorization-model.fga
   COPY openfga/authorization-model.json /etc/openfga/authorization-model.json
   ```
2. **Build the image**
   ```powershell
   docker build -t your-registry/dummy-credit-authz-infra:latest .
   ```
3. **Push to a container registry** (Docker Hub, Artifact Registry, etc.)
   ```powershell
   docker login your-registry
   docker push your-registry/dummy-credit-authz-infra:latest
   ```
4. **Update `docker-compose.yml`** to use the custom image instead of `openfga/openfga`:
   ```yaml
   services:
     openfga:
       image: your-registry/dummy-credit-authz-infra:latest
   ```

---

## License
This repository is licensed under the **MIT License** – see the `LICENSE` file.

---

## Contributing
Feel free to open pull requests for:
- Model refinements (`openfga/*.fga`)
- Additional migration scripts
- Documentation updates

All contributions must respect the existing `.gitignore` rules and **must not** expose secrets.

---

## Related repositories
- **dummy-credit-api** – the Java Spring Boot API that consumes this OpenFGA store.
- **Authorization-Models** – the original monorepo from which this infra repository was derived.
