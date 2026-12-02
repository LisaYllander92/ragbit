# CI/CD – grunderna (utvecklad version)

## Kort version

CI/CD = automatisering av vägen från **commit → produktion**.
Istället för att du manuellt kör tester, bygger och laddar upp till en server gör en **pipeline** det åt dig, varje gång du pushar kod.

---

## Problemet det löser

Utan CI/CD:

- "Det funkar på min dator"
- Någon glömmer köra testerna innan merge
- Releaser sker sällan, är stora och läskiga
- Deploy = manuellt jobb som kan gå fel

Med CI/CD:

- Varje push testas likadant, i en ren miljö
- Releaser är små och rutinmässiga
- Fel upptäcks inom minuter, inte veckor

---

## De tre begreppen

| Begrepp | Vad händer | Manuellt steg? |
|---|---|---|
| **Continuous Integration** | Kod mergas ofta, bygg + tester körs automatiskt | Nej |
| **Continuous Delivery** | Koden är alltid redo att släppas | Ja, godkänn release |
| **Continuous Deployment** | Koden släpps automatiskt om testerna går igenom | Nej |

**Skillnaden Delivery vs Deployment:** bara om produktionsdeployen görs manuellt eller automatiskt.

> CI går att ha utan CD, men CD kräver CI.

---

## Hur en pipeline ser ut

```
push/PR  →  build  →  test  →  (säkerhetskoll)  →  deploy staging  →  deploy prod
```

Varje steg kallas oftast **stage** eller **job**. Om ett steg failar stannar pipelinen och du får besked.

### Vanliga steg

1. **Checkout:** hämta koden
2. **Install:** installera dependencies (`npm ci`, `pip install` osv.)
3. **Lint / statisk analys:** kodkvalitet och stil
4. **Build:** kompilera/paketera (t.ex. bygga en Docker-image)
5. **Test:** unit, integration m.m.
6. **Deploy:** skicka till staging/produktion

---

## Viktiga ord att kunna

- **Pipeline / Workflow:** hela det automatiska flödet
- **Stage / Job:** ett steg / en uppgift i pipelinen
- **Trigger / Event:** vad som startar pipelinen (push, PR, tidsschema, manuellt)
- **Runner / Agent:** maskinen som kör jobben
- **Artifact:** fil som ett jobb producerar (build-output, testrapport) och som kan skickas vidare
- **Cache:** sparade dependencies så att nästa körning går snabbare
- **Secret:** lösenord/API-nycklar som lagras säkert i CI-verktyget (aldrig i koden!)
- **Environment:** dev / staging / production
- **Rollback:** gå tillbaka till föregående fungerande version

---

# GitHub Actions

GitHub:s inbyggda CI/CD och automation. Finns direkt i dina repos, inget extra verktyg att sätta upp.

Mer info:

- Översikt: https://github.com/features/actions
- Grundbegrepp (docs): https://docs.github.com/en/actions/get-started/understand-github-actions

## Så fungerar det (de 5 delarna)

```
Event  →  Workflow  →  Job(s)  →  Step(s)  →  Action eller script
                          ↓
                       Runner (VM/container som kör jobbet)
```

- **Event:** något som händer i repot och startar en workflow, t.ex. push, pull request, ny issue. Kan också startas på schema, via REST API eller manuellt
- **Workflow:** en automatiserad process definierad i en YAML-fil i `.github/workflows/`. Ett repo kan ha flera (t.ex. en för test, en för deploy, en som sätter labels på nya issues). En workflow kan även anropa en annan
- **Job:** en grupp steps som körs på samma runner. Jobb körs **parallellt som standard**, men du kan göra ett jobb beroende av ett annat (`needs:`) så att det väntar
- **Step:** körs i ordning inom ett job. Antingen ett eget skript (`run:`) eller en färdig action (`uses:`). Eftersom alla steps delar runner kan de dela data, t.ex. ett step bygger och nästa testar det som byggdes
- **Action:** återanvändbart paket som gör en specifik sak, t.ex. hämta repot, sätta upp rätt verktyg eller logga in mot molnet. Du kan skriva egna eller hitta färdiga i GitHub Marketplace
- **Runner:** servern som kör jobbet. Varje runner kör **ett job i taget** och varje körning får en **ny, nystartad VM**. GitHub erbjuder Ubuntu, Windows och macOS, eller så kan du köra egna (self-hosted)

**Matrix:** kör samma job flera gånger med olika kombinationer (t.ex. olika OS eller språkversioner).

**Mer än CI/CD:** Actions kan även automatisera annat i repot, t.ex. lägga labels på nya issues.

## Det här kan den

- **Hosted runners:** Linux, macOS, Windows, ARM, GPU och containers. Du kan även köra på egna maskiner (self-hosted runners)
- **Matrix builds:** testa samtidigt på flera OS och versioner av din runtime
- **Alla språk:** Node.js, Python, Java, Ruby, PHP, Go, Rust, .NET med flera
- **Live logs:** följ körningen i realtid, och dela länk till en specifik loggrad
- **Inbyggd secret store:** krypterade secrets på repo-, environment- eller organisationsnivå
- **Multi-container testing:** testa tjänst + databas via docker-compose
- **Actions Marketplace:** färdiga actions för det mesta (t.ex. `setup-node`, `setup-java`)
- **GitHub Packages:** paket- och container-registry som fungerar med `GITHUB_TOKEN`
- **Gratis för publika repos**, privata repos har ett antal inkluderade minuter beroende på plan

## Exempel: test med matrix + deploy

```yaml
# .github/workflows/ci.yml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]   # körs en gång per version
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test

  deploy:
    needs: test                         # körs bara om test lyckas
    if: github.ref == 'refs/heads/main' # bara på main, inte på PR
    runs-on: ubuntu-latest
    environment: production             # kan kräva manuellt godkännande
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh
        env:
          API_KEY: ${{ secrets.API_KEY }}   # hämtas från secret store
```

**Vad den gör:**

1. Vid push till `main` eller en PR körs testerna på Node 18, 20 och 22
2. Om alla lyckas och det är `main` körs `deploy`
3. `API_KEY` ligger säkert i GitHub (Settings → Secrets), aldrig i koden

---

# GitLab CI/CD

GitLabs CI/CD är en del av GitLab som en enda plattform för hela DevSecOps-flödet (kod, CI/CD, säkerhet, övervakning). Inga plugins behövs, det är inbyggt.

Mer info:

- Översikt: https://about.gitlab.com/topics/ci-cd
- Kom igång (docs): https://docs.gitlab.com/ci

## Så fungerar det

- Du lägger en fil som heter `.gitlab-ci.yml` i roten av repot
- Du definierar **stages** (ordning) och **jobs** (vad som körs i varje stage)
- Jobb i samma stage körs parallellt, stages körs i ordning
- Jobben körs av **runners**
- Vilken Docker-image jobbet körs i anger du med `image`

## Exempel: build, test och deploy

```yaml
# .gitlab-ci.yml
image: node:20

stages:
  - build
  - test
  - deploy

cache:
  key: $CI_COMMIT_REF_SLUG
  paths:
    - node_modules/

build:
  stage: build
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/            # skickas vidare till nästa stage
    expire_in: 1 week

test:
  stage: test
  script:
    - npm ci
    - npm test

deploy:
  stage: deploy
  script:
    - ./deploy.sh        # secrets sätts som CI/CD-variabler i GitLab
  environment: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

**Vad den gör:**

1. Bygger koden och sparar resultatet (`dist/`) som artifact
2. Kör testerna
3. Deployar bara när det gäller huvudgrenen
4. Cachar `node_modules` så att nästa körning går snabbare

---

## GitHub Actions vs GitLab CI/CD

| | GitHub Actions | GitLab CI/CD |
|---|---|---|
| **Konfigfil** | `.github/workflows/*.yml` (flera filer) | `.gitlab-ci.yml` (en fil) |
| **Struktur** | workflow → jobs → steps | stages → jobs → script |
| **Startas av** | events (`on:`) | pipeline-triggers + `rules:` |
| **Återanvändbart** | actions från Marketplace (`uses:`) | `include:`, templates |
| **Secrets** | Secrets (repo/env/org) | CI/CD-variabler |
| **Mellan jobb** | `needs:` + artifacts | stages + `artifacts:` |
| **Filosofi** | Automation kring allt i GitHub | En plattform för hela livscykeln |

Grundidén är densamma i båda: YAML-fil i repot → händelse startar pipeline → runner kör jobben → resultat visas på commit/PR.

---

## Tester i pipelinen

- **Unit:** små delar (funktioner, klasser), snabba
- **Integration:** delar tillsammans (t.ex. API + databas)
- **Regression:** säkerställer att gamla buggar inte kommer tillbaka
- **E2E:** hela flödet ur användarens perspektiv, långsammare

> Tumregel: många snabba tester, färre långsamma. Failar ett test ska bygget faila.

---

## Principer för bra CI/CD

- Allt som behövs för bygget ligger i **ett repo**
- **Små, täta** merges till huvudgrenen (trunk-based development)
- Bygget ska gå med **ett enda kommando**
- **Failande test = failat bygge**
- Testa i en miljö som **liknar produktion**
- Pipelinen ska vara **snabb** (helst minuter, inte timmar)
- **Alla** ser status och resultat
- Deploy ska vara så rutin att den kan göras **när som helst**

---

## Deploy-strategier (när du släpper)

- **Rolling:** byt ut servrar/instanser en i taget
- **Blue/green:** två identiska miljöer, byt trafik från gammal till ny på en gång (enkel rollback)
- **Canary:** släpp till en liten andel användare först, utöka om allt ser bra ut
- **Feature flags:** släpp koden men slå på funktionen senare

---

## Koppling till andra begrepp

- **DevOps:** kultur/arbetssätt där utveckling och drift samarbetar. CI/CD är ett nyckelverktyg.
- **Containers (Docker):** samma miljö i utveckling och produktion → färre "funkar hos mig"-problem
- **Microservices:** många små tjänster som kan byggas och släppas oberoende av varandra, och CI/CD gör det hanterbart
- **Agil utveckling:** CI/CD passar bäst med täta releaser, mindre bra med långa vattenfallsprojekt

---

## Fördelar

- Snabbare releaser
- Färre buggar i produktion
- Mindre manuellt arbete och stress
- Lättare att hitta fel (små ändringar) och rulla tillbaka
- Snabb feedback medan koden fortfarande är färsk i huvudet

---

## Andra verktyg

- **Jenkins**
- **CircleCI**
- **Azure DevOps Pipelines**

---

## Förslag på hur du lär dig

1. Skapa ett litet repo med ett enkelt projekt och några tester
2. Lägg till en GitHub Actions-workflow som kör testerna vid varje push
3. Lägg till lint + build
4. Lägg till en deploy (t.ex. till GitHub Pages eller en liten server)
5. Experimentera: cache, secrets, matrix, flera miljöer
6. Gör samma sak i GitLab CI för att se skillnaderna

---

## Källor

**Hämtade källor**

1. GitLab, "What is CI/CD?": https://about.gitlab.com/topics/ci-cd (texten du klistrade in). Används för: CI/CD-grunderna, pipeline, testtyper, principer, fördelar, DevOps, microservices och GitLab som plattform
2. GitHub, "GitHub Actions": https://github.com/features/actions. Används för: funktioner (runners, matrix, secrets, Marketplace, GitHub Packages, gratis för publika repos)
3. GitHub Docs, "Understanding GitHub Actions": https://docs.github.com/en/actions/get-started/understand-github-actions. Används för: de fem delarna (event, workflow, job, step, action, runner)
4. GitLab Docs, "Get started with GitLab CI/CD": https://docs.gitlab.com/ci. Används för: att `.gitlab-ci.yml` ligger i projektets rot och definierar stages, jobs och scripts (hittades vid en sökning efter länken till källa 1)

**Från Claudes egen kunskap (ej hämtat från källa)**

- YAML-exemplen för GitHub Actions och GitLab CI (kontrollera mot respektive dokumentation)
- Jämförelsetabellen GitHub Actions vs GitLab CI/CD
- Deploy-strategier (rolling, blue/green, canary, feature flags)
- Ordlistan (artifact, cache, rollback m.fl.)
- E2E-tester, listan över andra verktyg och inlärningsplanen

[Tillbaka till README ->](README.md)