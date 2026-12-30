# Ronja CRM Desktop Client

Desktop client (JavaFX + Spring Boot) for the "REST API Ronja Server" middleware CRM backend. Multi-module Maven
project targeting Java 25.

## Modules

- `ronja-internationalization` — locale/message resource bundles (`language/messages_en.properties`,
  `language/messages_sk.properties`) and i18n helper classes (`locale.i18n`). No dependencies on other modules.
- `ronja-service` — HTTP client layer talking to the remote CRM server. Depends on `ronja-internationalization`.
  - `service.clientapi` — `WebClient`-based clients per resource (e.g. `CustomerWebClient`, `RepresentativeWebClient`,
    `MetalDataWebClient`), all built through shared helpers in `service.util.ClientApiUtils` (generic
    fetch/put/post/delete over reactive `Mono`/`Flux`).
  - `service.domain` — plain domain model classes shared across the app.
  - `service.dto`, `service.service`, `service.validation` — DTOs, higher-level service orchestration, validation.
- `ronja-desktop` — JavaFX UI + Spring Boot bootstrap. Depends on `ronja-service`.
  - `desktop.component.<feature>` (customer, representative, dashboard, configuration, dialog, splashscreen,
    internationalization, common, util) — FXML controllers/components grouped by CRM feature area, each typically
    paired with an `.fxml` view in `src/main/resources`.
  - `RonjaDesktopApplication` boots Spring; `App`/`DesktopApplication`/`StageInitializer` wire the JavaFX
    `Application` lifecycle to the Spring context (splash screen shown while the app connects to the remote server).

Configuration lives in `ronja-desktop/src/main/resources/application.yml`: UI title/version/localization under
`spring.application.ui`, and REST endpoints for the remote server under `client.customers.base-url`,
`client.representatives.base-url`, `client.metals.base-url` (default target: `http://localhost:8087`). A local
backend + MySQL DB for manual testing can be started via `docker-compose.yml` (`docker compose up`), which exposes
the CRM server on port 8087.

## Build, test, lint

Use the Maven wrapper (`./mvnw` / `mvnw.cmd`); Java 25 is required.

```
mvnw verify                                  # full build: compiles, runs unit + integration tests, coverage
mvnw test -pl ronja-service                  # unit tests for one module only
mvnw test -pl ronja-service -Dtest=CustomerWebClientTest        # single unit test class
mvnw test -pl ronja-service -Dtest=CustomerWebClientTest#testFetchCustomer   # single test method
mvnw verify -pl ronja-service -Dit.test=CustomerWebClientIT      # single integration test (Testcontainers)
```

- Unit tests (`*Test.java`) run via `maven-surefire-plugin`; integration tests (`*IT.java`) run via
  `maven-failsafe-plugin` and typically extend `BasicWebClientIT`, which spins up Testcontainers (MySQL +
  `ronja-server` image) — these are slower and require Docker.
- Code style/migrations are managed with the OpenRewrite Maven plugin (recipes defined in `rewrite.yml`, e.g.
  removing static JUnit `Assertions` imports, import ordering). Run `mvnw rewrite:run` to apply recipes if asked to
  clean up imports/style.
- CI (`.github/workflows/tests.yml`) runs `mvnw verify` then `mvnw jacoco:report sonar:sonar` against SonarCloud.

## Conventions

- Package root is `com.ronja.crm.ronjaclient`; sub-packages match module purpose (`.desktop`, `.service`, `.locale`).
- Prefer non-static JUnit `Assertions` usage (`assertThat` via AssertJ's `WithAssertions`/`org.assertj.core.api`,
  not static `org.junit.jupiter.api.Assertions.*` imports) — enforced by the `NoStaticImport` OpenRewrite recipe.
- Reactive calls (`WebClient`) return `Mono`/`Flux`; client classes take a `baseUrl` constructor arg rather than
  injecting Spring-managed `WebClient` beans, so they can be instantiated directly against a Testcontainers URL in
  tests.
- Desktop UI features are organized by domain area under `desktop.component.<feature>`; when adding a new screen,
  add both the FXML resource and its controller/component class in the matching feature package.
- Version numbers for the JavaFX bundle/UI (`ronja-desktop/pom.xml` `main.class`, `application.yml`
  `spring.application.ui.version`) are tracked separately from the Maven `project.version` — update both together
  when bumping a client release.
