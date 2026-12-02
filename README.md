# ragbit

Separate repo for lectures 11–12 – RAG and dockerizing in the AI-OPS course.

## Setup

### 1. Initialize the project

Create the root project (a workspace root without its own package):

```bash
uv init --no-package --python 3.13
```

### 2. Create workspace packages

Separate packages for the backend and frontend, so they can be dockerized independently:

```bash
uv init --package backend
uv init --package frontend
```

### 3. Add dependencies

Add the dependencies in each package's `pyproject.toml`, and also in the root `pyproject.toml`.

### 4. Install everything

```bash
uv sync --all-packages
```

## Dockerizing

![Dockerize overview](dockerize.png)

### 1. Create Dockerfiles

Put one Dockerfile per service in the `dockerfiles/` folder, e.g. `dockerfiles/frontend.dockerfile` and `dockerfiles/backend.dockerfile`.

Example (frontend):

```dockerfile
FROM python:3.13-slim

# Create /app in the root of the container and move into it
WORKDIR /app/

# Copy the frontend folder to /app/frontend (we are still in /app)
COPY frontend frontend

# Instead of installing the package, keep the folder structure as it is
# so that the imports keep working
ENV PYTHONPATH=/app/frontend

# Install uv
RUN pip install --no-cache-dir uv

# Move to the folder with the files we want to run (app.py)
WORKDIR /app/frontend/src/frontend

# Install the dependencies (without dev packages)
RUN uv sync --no-dev

# Start the app
CMD ["uv", "run", "streamlit", "run", "app.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

### 2. Create `docker-compose.yml`

```yaml
services:
  backend:
    container_name: backend
    build:
      context: .                                   # this folder
      dockerfile: dockerfiles/backend.dockerfile
    ports:
      - "8000:8000"
    env_file:
      - .env                                       # injected into the container at runtime, not baked into the image
    image: backend:v1

  frontend:
    container_name: frontend
    build:
      context: .
      dockerfile: dockerfiles/frontend.dockerfile
    ports:
      - "8501:8501"
    depends_on:
      - backend
    environment:
      - API_URL=http://backend:8000                # app.py must read API_URL so the address is correct
    image: frontend:v1
```

> **Note:** Inside Docker, the frontend reaches the backend via the service name (`backend`), not `localhost`.

### 3. Build and run

```bash
# Build and start everything in the background
docker compose up -d

# Rebuild and restart only the frontend
docker compose up -d --build frontend
```

Then open:
- Frontend: http://localhost:8501
- Backend: http://localhost:8000

## Useful Docker commands

### Inspect

```bash
docker ps                    # running containers
docker ps -a                 # all containers (including stopped)
docker images                # list images
docker logs backend          # show logs for a container
docker logs -f backend       # follow logs live
docker exec -it backend sh   # open a shell inside a running container
```

### Start / stop

```bash
docker compose stop          # stop all services
docker compose start         # start them again
docker compose restart backend
docker stop backend          # stop a single container
```

### Remove containers

```bash
docker rm backend            # remove a stopped container
docker rm -f backend         # force remove (stops it first)
docker container prune       # remove all stopped containers
docker compose down          # stop and remove containers + network for this project
```

### Remove images

```bash
docker rmi backend:v1        # remove an image (its containers must be removed first)
docker rmi -f backend:v1     # force remove
docker image prune           # remove dangling (untagged) images
docker image prune -a        # remove all images not used by a container
docker compose down --rmi all   # stop everything and remove the images too
```

### Clean up everything

```bash
docker system prune          # remove stopped containers, unused networks, dangling images
docker system prune -a       # same, but also all unused images (use with care!)
```

# CI - Continuous Integration
## Vad är Continuous Integration (CI)?

**CI** är en arbetsmetod där kodändringar automatiskt byggs och testas varje gång de skickas in till repot, så att fel upptäcks tidigt innan koden når `main`.

### Grundidé
- Utvecklare jobbar i egna branches och öppnar en **pull request** (PR) mot `main`
- Varje PR triggar automatiskt en **pipeline** (t.ex. via GitHub Actions)
- Pipelinen körs på en ren virtuell maskin (runner), så den visar vad som faktiskt finns i repot
- Går något fel **blockeras merge** tills det är åtgärdat

### Vår CI-pipeline
| Jobb | Syfte |
|------|-------|
| `lint` | Statisk kodkontroll och formatering med Ruff |
| `evals-tests` | LLM-evals som kontrollerar att RAG-agenten svarar korrekt |
| `docker-test` | Smoke test: bygger containrarna och kontrollerar att backend och frontend startar |

Jobben körs i ordning (`lint` → `evals-tests` → `docker-test`), och ett fel stoppar kedjan.

### Fördelar
- Fel hittas tidigt, när de är billiga att åtgärda
- Konsekvent kodstil i hela teamet
- Trygghet att merga: `main` är alltid i fungerande skick
- Automatiserad kvalitetskontroll istället för manuella kontroller

### Viktiga begrepp
- **Workflow:** hela automatiseringen, definierad i en YAML-fil under `.github/workflows/`
- **Job:** en grupp steg som körs på en egen runner
- **Step:** en enskild åtgärd, t.ex. `uv run ruff check .`
- **Secrets:** känsliga värden (API-nycklar) som lagras krypterat i GitHub
- **Branch protection / ruleset:** kräver att checkarna passerar innan merge

### Lärdomar
- CI kör bara det som finns i git. Det som fungerar lokalt men är ignorerat av `.gitignore` saknas på runnern.
- Jobbnamnen i workflowen måste matcha exakt med required checks i rulesetet.
- Visa loggar efter att testerna körts (`if: always()`), så syns felen när något går snett.

*Nästa steg: Continuous Deployment (CD) – automatisk deploy till Azure när koden mergas till `main`.*

## Setup and test
### Setup
*Install ruff to your dev packages - go to the root of your repo and run*
```bash
uv add --dev ruff
```
*Also add pre-commit to your pyproject.toml and the following*
```toml
[dependency-groups]
dev = ["ruff>=0.17.6", "pre-commit"]

[tool.ruff]
line-length = 100
target-version = "py313"

[tool.ruff.lint]
select = [
    "E",  # pycodestyle errors, E501 line too long, E711 comparison to None
    "F",  # pyflakes, F401 - imported but unused, F841 - local variable assigned but not used
    "I",  # import sorting
    "B",  # bugbear - design problems
    "UP", # pyupgrade - modernize code
]
```

`.pre-commit-config.yaml`
```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.17.6 # use the version you have in uv.lock
    hooks:
      - id: ruff-check # linting
        args: [--fix, --exit-non-zero-on-fix]
      - id: ruff-format # formatting (optional, remove if you don't use ruff format)
```

Install the hook and run the checks:
```bash
uv run pre-commit install      # runs ruff automatically on each commit (staged files only)
uv run ruff check .            # lint all files
uv run ruff check . --fix      # auto-fix what can be fixed
```

Create the workflow file:
```
.github/workflows/ci.yaml
```
*(`cd.yaml` skapas först när CD-delen görs. En tom workflow-fil ger felet "No event triggers defined in `on`".)*

### Secrets
Go to GitHub → repo → **Settings → Secrets and variables → Actions → New repository secret** and add:

| Secret | Används till |
|--------|--------------|
| `NVIDIA_API` | LLM-modellen |
| `COHERE_API_KEY` | Embeddings |
| `LOGFIRE_TOKEN` | Skicka traces till Logfire |
| `LOGFIRE_API_KEY` | Läsa Logfire remote variables (prompts), annars kraschar backend vid start |

> Secrets visas aldrig igen efter att de sparats. Namnen måste vara exakt desamma som i `ci.yaml` (`${{ secrets.NAMN }}`).

### Docker (lokalt)
Ge images och services unika namn om du har flera projekt, annars kan Docker återanvända fel image:
```yaml
services:
  backend_ragbit:
    image: backend_ragbit:v1
  frontend_ragbit:
    image: frontend_ragbit:v1
    environment:
      - API_URL=http://backend_ragbit:8000   # servicenamnet är värdnamnet i Docker-nätverket
```
```bash
docker compose build --no-cache
docker compose up -d
```
Kolla att rätt backend svarar: `http://localhost:8000/docs`

### LanceDB tip
LanceDB-versionerna (`*.manifest`) får **inte** ligga i `.gitignore`, annars hittar containern inte tabellen. Committa knowledge base inklusive manifest-filerna.

### Lint all files locally
Pre-commit kollar bara staged files. För att köra på allt:
```bash
uv run ruff check . --fix
uv run ruff format .
uv run pre-commit run --all-files
```

### CI workflow (`.github/workflows/ci.yaml`)

- Triggas vid **pull request mot `main`**
- Tre jobb som körs i kedja (DAG): `lint` → `evals-test` → `docker-test`
- Varje jobb körs på en egen runner (`ubuntu-latest`, en ny virtuell maskin). Publika repon får gratis Actions-minuter.
- Gemensamma steg i varje jobb:
  - `actions/checkout` – hämtar koden
  - `astral-sh/setup-uv` med Python 3.13
  - `uv sync --all-packages`

**1. lint**
```bash
uv run ruff check .
uv run ruff format --check .
```

**2. evals-test** (`needs: lint`)
- Secrets läggs som miljövariabler: `NVIDIA_API`, `COHERE_API_KEY`, `LOGFIRE_TOKEN` (`${{ secrets.NAMN }}`)
- Starta backend i bakgrunden, eftersom varje step har ett eget shell:
  ```bash
  nohup uv run uvicorn api:app --host 0.0.0.0 > uvicorn.log 2>&1 &
  ```
  - `nohup` håller processen vid liv efter att steget är klart
  - `2>&1` skickar även fel till loggen
  - `&` kör processen i bakgrunden
- Vänta på backend med `curl` (15 försök, 4 s mellan varje)
- Visa loggen med `if: always()` → `cat uvicorn.log`
- Kör evals:
  ```bash
  cd tests && uv run evals.py
  echo $?
  ```

**3. docker-test** (`needs: evals-test`) – smoke test
- Skapa `.env` från secrets
- `docker compose up --build backend` → kolla att backend lever
- Starta frontend → kolla att frontend lever
- Vid fel: visa `docker compose logs`
- Alltid (`if: always()`): `docker compose down -v` för att städa upp

### Eval-script (`tests/evals.py`)
Använder Pydantic Evals med ett dataset av cases, en deterministisk evaluator (ordgräns), LLM-judges, max duration (30 s) och max model requests (3).

För att CI ska faila måste scriptet avsluta med felkod:
```python
if report_has_failures or pass_rate < THRESHOLD:
    sys.exit(1)
```
Kontrollera lokalt med `echo $?` (0 = ok, 1 = failade).

> Använd pytest tillsammans med evals om appen har fler vanliga tester.

### Skydda `main` (Ruleset)
GitHub → repo → **Settings → Rules → Rulesets → New branch ruleset**

- Namn: `protect-main`, **Enforcement: Active**
- **Target:** *Include default branch* (annars skyddas ingenting)
- Restrict deletions
- Require pull request before merging (0 approvals om du jobbar själv)
- Block force pushes
- Require status checks to pass (+ *require branches to be up to date*)
  - Lägg till `lint`, `evals-test`, `docker-test`
  - Namnen måste vara **exakt samma som jobbnamnen** i `ci.yaml`
  - Välj *GitHub Actions* som källa. Den dyker upp först efter att CI har körts minst en gång.

### Arbetsflöde
```bash
git checkout -b ragbit_ci
git add . && git commit -m "..."
git push origin ragbit_ci
```
1. Skapa PR → CI startar automatiskt
2. Failar ett jobb är merge-knappen blockerad, så fixa och pusha till samma branch (CI körs om)
3. Alla checks gröna → merge

> Om evals failar: ändra prompt, design eller modell. Gör inte testerna enklare, för poängen är att förbättra systemet.

*Nästa steg: CD – deploy till Azure Container Registry (ACR), uppdatera backend container app och frontend web app.*

[**Mer om CI och GitHub Actions ->**](more_on_ci.md)

# CD - Continuous Deployment

lägg til kod i cd.yaml (från kursrepo) [se fil](workflows/cd.yaml)

skapa infra mapp och lägg till filer (från repo) med acr, api, input-variables, outputs,providers, rendom och resource-group.tf

terraform init

terraform apply -auto-approve # skapa resurser

uppdatera docker-compose med acrdemorddu7w.azurecr.io/frontend och backend i image och ändra v1 till latest

I azure - resource group - container registry - access key:
- kopiera dessa secrets till github secrets:
 login-server: ${{ secrets.REGISTRY_URL }}
username: ${{ secrets.REGISTRY_USERNAME }}
password: ${{ secrets.REGISTRY_PASSWORD }}
