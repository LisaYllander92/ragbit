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


# CD - Continuous Deployment (till Azure)

## 1. Översikt och mål

- Föregående videor: byggt RAG-appen (backend i FastAPI + Pydantic AI, Pydantic Evals, Logfire, LanceDB, dockeriserad) samt CI-delen (linting, eval-tester och Docker smoke test i GitHub Actions).
- Nu: **continuous deployment** till Azure.
- Azure-resurser som används:
  - **ACR** (Azure Container Registry) – lagrar Docker-images
  - **ACA** (Azure Container App) – backend
  - **Azure Web App** (App Service) – frontend
- Infrastrukturen skapas med **Terraform** (infrastructure as code) så att den går att återanvända.

## 2. Verktyg och "installationer" som används

Videon går inte igenom själva installationen av verktygen utan förutsätter att de redan finns:

| Verktyg | Används till |
|---|---|
| Git / GitHub | Versionshantering, pull requests, GitHub Actions |
| VS Code | Kodredigering |
| Terraform | Skapa Azure-infrastruktur |
| Docker / Docker Compose | Bygga och tagga images |
| Make | Genväg för infrastrukturkommandon (`make`-mål för infra) |
| Azure-konto (portalen) | Resurser, ACR-inloggningsuppgifter, konfiguration |
| Logfire | Loggning och övervakning |

Terraform-provider som används: **AzureRM** (samt `random` för unika namn).

## 3. Förberedelser i Git

1. Uppdatera `main` med `git pull`.
2. Skapa en ny gren för CD-arbetet: `git checkout -b ragbit-cd`.
3. Kontrollera grenarna med `git branch` (finns `ragbit-ci` och `ragbit-cd`).

## 4. Terraform – sätta upp infrastrukturen

1. Skapa en `infra`-mapp (via `make` för infrastruktur) och klistra in Terraform-koden (finns i GitHub-repots beskrivning).
2. Koden innehåller:
   - **Input-variabler:** resource group-namn (`RG-ragbit`), location (**Sweden Central**), projektnamn (`ragbit`), image-tagg (ACR demo).
   - **Container registry** (ACR) med en slumpad sträng i namnet för att göra det unikt.
   - **Providers:** AzureRM.
   - **API (backend):** Container App Environment + Container App med en startmall (template).
   - **Outputs:** variabelnamn som kan användas senare (behövs egentligen inte).
   - **Frontend:** App Service Plan + Web App.
3. Notering om region: Web App lades i **Norway East** eftersom Sweden Central var överbelastad vid förberedelserna. Regionen får skilja sig från Container Appen, men **Web App och App Service Plan måste ligga i samma region**.
4. Kör kommandona:
   ```bash
   cd infra
   terraform init
   terraform apply -auto-approve
   ```
5. Standard-`.gitignore` för Terraform används så att inga hemligheter hamnar i repot.

## 5. Kontrollera resultatet i Azure-portalen

I resursgruppen `RG-ragbit` skapades:

- ACR (Container Registry)
- ACA (Container App) och Container App Environment (CAE)
- App Service Plan (ASP) och Web App

I ACR:

- **Repositories:** tomma än så länge.
- **Access keys:** *Admin user* är aktiverat – här finns **registry name, login server och username/password**, som används i GitHub Actions.

## 6. GitHub Secrets för ACR

I GitHub-repot: **Settings → Secrets and variables → Actions → New repository secret**. Skapa tre secrets:

| Secret | Värde |
|---|---|
| `REGISTRY_URL` | Login server från ACR |
| `REGISTRY_USERNAME` | Username från ACR |
| `REGISTRY_PASSWORD` | Password från ACR |

(Anmärkning i videon: URL och username hade kunnat vara *variables* i stället för secrets.)

## 7. CD-workflow (`.github/workflows/cd.yaml`)

Workflowen triggas vid **push till `main`**, dvs. när en pull request har klarat CI och mergats.

- **Permissions:** `contents: read` och `id-token: write` (OIDC – förklaras i nästa video).
- **Job:** `push-azure-acr`, körs på `ubuntu-latest`.
- **Steg:**
  1. **Checkout** av koden (`actions/checkout`).
  2. **Bygg images:** `docker compose build` för backend och frontend.
  3. **Logga in på ACR** med secrets (`REGISTRY_URL`, `REGISTRY_USERNAME`, `REGISTRY_PASSWORD`).
  4. **Tagga och pusha images:**
     - Backend taggas med både `latest` och `github.sha` (commit-hash) → unik version + senaste.
     - Frontend taggas endast med `latest` (uppdateras via webhook).

## 8. Fixa Docker Compose

- Lägg till `platform: linux/amd64` för både backend och frontend (utvecklaren kör Mac med ARM-chip; gör även att manuell push till ACR fungerar).
- Sätt **image-namnet** till `<login server>/backend:latest` och `<login server>/frontend:latest` så att det matchar ACR.

## 9. Commit, push och pull request

1. `git add .`
2. `git commit -m "infra and cd"`
3. `git push origin ragbit-cd`
4. Skapa pull request mot `main` på GitHub → CI körs automatiskt.

## 10. Felsökning av CI

- **CI-evals misslyckades** på grund av fel jämförelseoperator i eval-logiken: `>` skulle vara `<` (om pass rate är lägre än 0,5 ska testet faila).
- Fix: rätta logiken, `git add .`, `git commit -m "fix eval wrong logic"`, `git push origin ragbit-cd`.
- För att köra snabbare i demot kommenterades **Docker-testet bort**, och motsvarande **required status check** (docker test) togs bort i repots rule set (kräver MFA). *Detta är en genväg för demon och rekommenderas inte i riktiga projekt.*
- När alla checks passerade: **Merge pull request → Confirm merge**.

## 11. CD körs vid merge till main

- Merge till `main` triggar CD-workflowen: bygg images → logga in på ACR → tagga och pusha.
- Logfire visar även eval-körningarna från CI.

## 12. Verifiera images i ACR

Under **Repositories** finns nu:

- `backend` med två taggar: `latest` och specifik SHA
- `frontend` med taggen `latest`

## 13. Konfigurera backend (Azure Container App)

1. Öppna Container App (`ragbit-api`) → **Containers**.
2. Välj **Azure Container Registry**, rätt registry, image **backend**, tagg **latest**.
3. Justera resurser (CPU/minne, t.ex. 2 och 4 – "lite kraftfullare").
4. Lägg till **miljövariabler** (manuell inmatning som källa):
   - Logfire-token
   - Nvidia API-nyckel
   - Cohere API-nyckel
5. Spara som **ny revision**.

## 14. Konfigurera frontend (Azure Web App)

1. Öppna Web App → **Environment variables**:
   - `WEBSITES_PORT` = `8501`
   - `API_URL` = backendens URL (`https://ragbit-api…azurecontainerapps.io`, kopierad från Container Appen)
2. Klicka **Apply**.
3. Öppna **Deployment Center**:
   - Källa: **Container registry** → Azure Container Registry
   - Registry, **admin credentials**, image `frontend`, tagg `latest`
   - **Continuous deployment: På**
4. Spara.

## 15. Testa deploymenten

- Frontend-domänen kan ta några minuter första gången (långsam första start); starta om vid behov.
- **Backend:** rotsidan ger "Not found" (förväntat), men `/docs` visar FastAPI Swagger UI. Test: skicka en fråga (t.ex. "Why are some rabbits short?") via POST och få svar.
- **Logfire:** visar FastAPI-requests och indata från testet.
- **Frontend:** sidan laddas och en fråga kan skickas med lyckat svar.

## 16. Aktivera webhook för automatisk frontend-uppdatering

1. I Web App → Deployment Center: **stäng av** continuous deployment, spara, **slå på** igen och spara.
2. I ACR → **Webhooks**: en ny webhook (`ragbit web app`) har skapats automatiskt.
3. Webhooken gör att Web App uppdaterar sig själv när frontend-imagen i ACR ändras.

## 17. Demo: automatisk frontend-uppdatering

1. Ändra titeln i frontend-koden till "cool rag bit".
2. `git add .` → `git commit -m "updated a cool title in web app"` → `git push origin ragbit-cd`.
3. Skapa ny pull request (`ragbit-cd` → `main`) → CI körs → merge.
4. CD körs och pushar ny `latest`-image till ACR.
5. Webhooken triggar Web App att uppdatera sig – ny titel ("Super cool rag bit") syns på sidan. ✅

## 18. Avslutning och nästa steg

- **Fungerar nu:** CD till ACR och automatisk deployment av **frontend** via webhook.
- **Saknas:** automatisk deployment av **backend** (Container App) – hanteras i nästa video.
- **Nästa video:** *Managed Azure Identity and Container App* – innehåller bl.a. **OIDC** och kontinuerlig deployment av backend.

---

## Snabb överblick – flödet

```
Lokal kod → git push → Pull request → CI (lint + evals [+ docker test])
        → Merge till main → CD-workflow:
              bygg images → logga in på ACR → tagga & pusha
        → ACR
              ├─ frontend:latest ──(webhook)──► Azure Web App uppdateras automatiskt
              └─ backend:latest / :sha ──► Container App (manuell uppdatering tills vidare)
```
