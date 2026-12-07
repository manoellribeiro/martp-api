<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="previews/art-berlin.png" alt="Colorful Map art of Reichenberger Straße, Berlin"/>
      <br/><sub>📍 Reichenberger Straße, Berlin, Germany</sub>
    </td>
    <td align="center" width="50%">
      <img src="previews/art-evora.png" alt="Colorful Map art of Rua 5 de Outubro, Évora"/>
      <br/><sub>📍 Rua 5 de Outubro, Évora, Portugal</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="previews/art-santa-cruz.png" alt="Pointillism art of Seabright Avenue, Santa Cruz"/>
      <br/><sub>📍 Seabright Avenue, Santa Cruz, United States</sub>
    </td>
    <td align="center" width="50%">
      <img src="previews/art-paris.png" alt="Classic art of Avenue du Président Wilson, Paris"/>
      <br/><sub>📍 Avenue du Président Wilson, Paris, France</sub>
    </td>
  </tr>
</table>

<h1 align="center">Martp API</h1>

<p align="center">
  <a href="https://www.gnu.org/licenses/gpl-3.0"><img alt="License" src="https://img.shields.io/badge/License-GPLv3-blue.svg"/></a>
  <a href="https://github.com/manoellribeiro/martp-api/actions/workflows/pull_request.yml"><img alt="Build Status" src="https://github.com/manoellribeiro/martp-api/actions/workflows/pull_request.yml/badge.svg"/></a>
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white"/>
  <img alt="Ktor" src="https://img.shields.io/badge/Ktor-087CFA?logo=ktor&logoColor=white"/>
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white"/>
  <img alt="Google Cloud Run" src="https://img.shields.io/badge/Cloud%20Run-4285F4?logo=googlecloud&logoColor=white"/>
</p>

<div align="center">
  <p align="center">
    The backend behind the Martp apps and its Digital Exhibition
  </p>
</div>

> [!NOTE]
> Every art created on Martp can join the **Digital Exhibition**, a shared gallery where everyone can explore arts created from all around the world. Visit it at [martp.app/exhibition](https://martp.app/exhibition).

## About The Project

Martp is an interactive art generator that uses geolocation as a user interaction interface. It is an open-source and educational project developed at the Federal University of Bahia by student Manoel Ribeiro. This repository is its backend, used by the [Android app](https://github.com/manoellribeiro/map-arts) by the web app at [martp.app](https://martp.app) and by the [Digital Exhibition](https://martp.app/exhibition).

### Features

* Stores every map art created in the apps, with its image and the optional username of its artist.
* Serves the approved arts to the Digital Exhibition, filtered by continent, plus a random selection of arts for the exhibition globe.
* Works out the continent and country of each art from its coordinates, with bundled country borders and no outside call.
* Reverse geocodes a location (street, city and country) through [Nominatim](https://nominatim.org/), in the user's language.
* Single source of the color palettes used by the Colorful Map style, including campaign palettes (for example Pride in June).
* Only the real Martp apps can call it, with [Firebase App Check](https://firebase.google.com/docs/app-check), plus per-IP rate limits.
* Every art is moderated by hand before it reaches the exhibition.
* Runs entirely on free tiers.

<p align="center">
  <a href="https://martp.app/exhibition"><img src="previews/exhibition-globe.png" width="480" alt="The Digital Exhibition globe, with pins on the arts around the world"/></a>
  <br/><sub>The Digital Exhibition globe, fed by <code>GET /map-arts/exhibition/globe</code></sub>
</p>

## Endpoints

Every endpoint needs a valid App Check token in the `X-Firebase-AppCheck` header, except `GET /health`.

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/map-arts` | Saves an art. Multipart with an `art` JSON part and an `image` PNG part. Answers `201`. |
| `GET` | `/map-arts/exhibition` | Approved arts, newest first. Optional `?continent=EUROPE`. |
| `GET` | `/map-arts/exhibition/continents` | Continents with approved arts, and how many each has. |
| `GET` | `/map-arts/exhibition/globe` | A new random selection of approved arts for the globe on every call. |
| `GET` | `/geocoding/reverse` | `?latitude=..&longitude=..&language=pt-BR` → `{ street, city, country }`. |
| `GET` | `/color-palettes` | Available color palettes, the first one is the default. |
| `GET` | `/health` | Public keep-warm ping. Answers `204`. |

Errors always answer `{ "error": "<FailureName>", "message": "..." }`, so the apps can tell failures apart by `error`.

## Tech stack & Open-source libraries

- [Kotlin](https://kotlinlang.org/) 2.4 on JVM 21, with [Coroutines](https://github.com/Kotlin/kotlinx.coroutines) for asynchronous work.
- [Ktor](https://ktor.io/) 3 with the Netty engine.
  - Authentication (JWT): checks Firebase App Check tokens locally against Google's public keys.
  - Rate Limit, CORS, Status Pages, Call Logging and Content Negotiation.
  - [Ktor Client](https://ktor.io/docs/client-create-new-application.html) (CIO engine): calls Nominatim.
- [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization): JSON.
- [Koin](https://insert-koin.io/): dependency injection.
- Database
  - [PostgreSQL](https://www.postgresql.org/) 17.
  - [Exposed](https://github.com/JetBrains/Exposed) over JDBC: queries.
  - [HikariCP](https://github.com/brettwooldridge/HikariCP): connection pool.
  - [Flyway](https://github.com/flyway/flyway): SQL migrations.
- [AWS SDK for Kotlin](https://github.com/awslabs/aws-sdk-kotlin) (S3): stores the images in [Cloudflare R2](https://developers.cloudflare.com/r2/), and in [RustFS](https://github.com/rustfs/rustfs) locally.
- [JTS](https://github.com/locationtech/jts) + [Natural Earth](https://www.naturalearthdata.com/) 1:50m country borders: the continent of each art.
- [Logback](https://logback.qos.ch/) + [logstash-logback-encoder](https://github.com/logfellow/logstash-logback-encoder): JSON logs for Google Cloud Error Reporting.
- Tests
  - [JUnit 6](https://junit.org/) and [MockK](https://mockk.io/) for unit tests, with [kotlinx-coroutines-test](https://github.com/Kotlin/kotlinx.coroutines/tree/master/kotlinx-coroutines-test).

## Architecture

**Martp API follows a layered architecture**: each request goes through Routes → Controller → Repository → DAO or Service, and each layer only knows the interface of the one below it.

```mermaid
flowchart LR
    Apps["Android app<br/>Web app<br/>Exhibition"]

    subgraph API["Martp API (Ktor)"]
        direction TB
        Plugins["App Check · Rate limits<br/>Status Pages"]
        Routes["Routes"]
        Controllers["Controllers<br/>(validation)"]
        Repo["MartpRepository"]
        DAOs["DAOs<br/>(Exposed)"]
        Services["Services<br/>(storage, geocoding, region)"]
        Plugins --> Routes --> Controllers --> Repo
        Repo --> DAOs
        Repo --> Services
    end

    DB[("PostgreSQL<br/>(Neon)")]
    R2[("Cloudflare R2<br/>images")]
    Nominatim["Nominatim"]

    Apps -- "X-Firebase-AppCheck" --> Plugins
    DAOs --> DB
    Services --> R2
    Services --> Nominatim
```

### Architecture Overview

- **Routes** only deal with HTTP: paths, parameters, reading the body and the success status.
- **Controllers** validate the request, apply the business rules and map the result to a response.
- **`MartpRepository`** is the single entry point for data. It combines the database and the outside services, and turns low-level exceptions into `Failure`s.
- **DAOs** only run queries. **Services** talk to outside systems (R2, Nominatim) and to the bundled country borders.
- Expected errors are modeled as `Failure` types (for example `AddressNotFoundFailure`), and `StatusPages` is the only place that turns them into HTTP answers.

### Data

- Tables: `users`, `map_arts` and `color_palettes`, created by the [Flyway migrations](src/main/resources/db/migration).
- **Soft delete only**: every table has `created_at`, `updated_at`, `is_deleted` and `deleted_at`, kept by a database trigger. Rows are never removed.
- The images live in the bucket as `<artId>.png`. The database keeps only the key, and the public URL is built when reading.

## Infrastructure

| Piece | Service |
| --- | --- |
| API | [Google Cloud Run](https://cloud.google.com/run), `europe-west1`, served at `api.martp.app` |
| Database | [Neon](https://neon.tech/) PostgreSQL 17, Frankfurt |
| Images | [Cloudflare R2](https://developers.cloudflare.com/r2/), served at `images.martp.app` |
| Container images | Google Artifact Registry |
| Monitoring | Google Cloud Error Reporting |
| Keep-warm ping | Google Cloud Scheduler, `GET /health` every 5 minutes |

## Testing & CI

- Unit tests cover the controllers and the repository with JUnit 6 + MockK, and follow the Given/When/Then pattern. No database is needed to run them.
- Every pull request to `main` runs `./gradlew build` in [GitHub Actions](.github/workflows/pull_request.yml).
- Pushing a tag runs the tests, builds the Docker image, pushes it to Artifact Registry and [deploys it to Cloud Run](.github/workflows/release.yml). GitHub logs in to Google Cloud with Workload Identity Federation, so no key is stored.

Run the tests locally with:

```sh
./gradlew test
```

## Open APIs

Martp API uses [Nominatim](https://nominatim.org/) for reverse geocoding, following its [usage policy](https://operations.osmfoundation.org/policies/nominatim/) (at most 1 request per second). Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Country borders come from [Natural Earth](https://www.naturalearthdata.com/), in the public domain.

## Getting Started

### Prerequisites

- JDK 21.
- [Docker](https://www.docker.com/), to run PostgreSQL and RustFS (a local S3 server).

### Installation

1. Clone the repo
   ```sh
   git clone git@github.com:manoellribeiro/martp-api.git
   ```
2. Start PostgreSQL (`:5432`) and RustFS (`:9000`, console on `:9001`)
   ```sh
   docker compose up -d
   ```
3. Run the API on `http://localhost:8080`. The migrations run on startup, and every setting has a default that points to Docker Compose, so no variable is needed.
   ```sh
   ./gradlew run
   ```
4. Call it from the apps with an App Check **debug token** (debug provider, registered in the Firebase console), or check that it's up:
   ```sh
   curl -i http://localhost:8080/health
   ```

Production settings are environment variables, listed in [`.env.example`](.env.example).

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Check the repo issues to see any suggestion of new features.
2. Fork the Project
3. Create your Feature Branch `git checkout -b feat/newFeature`
4. Commit your Changes `git commit -m 'feat: add some amazing new feature'`
5. Push to the Branch `git push origin feat/newFeature`
6. Open a Pull Request

<!-- LICENSE -->
## License

Distributed under the GNU GENERAL PUBLIC LICENSE v3. See `LICENSE` for more information.

<!-- CONTACT -->
## Contact

Manoel Ribeiro - [Linkedin](https://www.linkedin.com/in/manoellribeiro/)

## Acknowledgments

* [Federal University of Bahia](https://www.ufba.br/)
* [Icon Lab UFBA](https://www.instagram.com/lab.icon/)
* [IHAC UFBA](https://ihac.ufba.br/pt/home/)
* [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
* [Natural Earth](https://www.naturalearthdata.com/)
