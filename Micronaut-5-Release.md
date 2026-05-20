# Micronaut 5 Release

The Micronaut Foundation is excited to announce the general availability (GA) release of [Micronaut](https://micronaut.io) Framework 5!

Micronaut 5 is represented by the Micronaut Platform BOM and brings the framework, its modules, and the managed dependency ecosystem up to current major versions. Micronaut 4 was introduced almost three years ago, so Micronaut 5 is both a major framework release and a broad platform refresh across more than 70 Micronaut modules.

As always, Micronaut continues to focus on doing as much work as possible at build time, reducing runtime overhead, and improving startup time and memory usage.

---

## Baselines

Micronaut 5 updates the baseline platform to:

- **Java 25**
- **Apache Groovy 5.0.6**
- **Kotlin 2.3.21**
- **GraalVM 25.0.3**

The platform also aligns the test ecosystem with these baselines, including **JUnit 6.0.3**, **Kotest 6.1.9**, and **Spock 2.4 for Groovy 5**.

---

## Core Framework

### Build-time and runtime improvements

The IoC container and compile-time infrastructure have received substantial work in Micronaut 5. Bean resolution, qualifier handling, replacement metadata, eager initialization, and runtime annotation processing were refined to reduce runtime work and improve predictability.

The bean context was reworked in several areas during the Micronaut 5 development cycle, including precomputed bean indexes, compile-time `@Replaces` handling, and broader bean context optimizations. Together, these changes continue Micronaut's focus on startup performance and low runtime overhead.

Micronaut 5 also adds support for `jakarta.annotation.Priority`, mapping it to Micronaut's bean and HTTP filter ordering semantics.

### HTTP

On the HTTP side, HTTP/3 support on the Netty stack is now stable. Micronaut 5 also includes a multipart/form handling refactor that introduces a lower-level, more server-independent form API and improves resource management in higher-level binders.

The platform manages **Netty 4.2.13.Final**, which is especially relevant for users relying on Netty internals, native transports, HTTP/3, or QUIC support.

### Nullability and Kotlin interoperability

Micronaut APIs now embrace nullability annotations, specifically **JSpecify 1.0.0**, with `@NullMarked` adoption across the codebase and stronger static-analysis integration. The result is clearer API contracts, improved Kotlin interoperability, and better IDE feedback.

### Resilience APIs

In addition to the existing annotation-driven model, Micronaut 5 offers programmatic retry and circuit breaker APIs. These changes make it possible to define typed retry and circuit breaker policies in code and reuse them for synchronous, reactive, and asynchronous flows.

---

## Configuration

### Config imports and `PropertySourceImporter`

Micronaut 5 supports config imports and a `PropertySourceImporter` SPI, enabling configuration loading from files, classpath locations, environment variables, config trees, and custom importer implementations.

This new approach deprecates bootstrap configuration support, which may be removed in Micronaut 6.

Several Micronaut modules now integrate with this model:

- **Micronaut AWS 5.0.0** adds config import support for AWS Parameter Store and AWS Secrets Manager.
- **Micronaut Azure 6.0.0** adds Azure Key Vault config import support.
- **Micronaut GCP 6.0.0** adds Google Secret Manager config import support.
- **Micronaut Discovery Client 5.0.0** adds distributed config import support.
- **Micronaut Kubernetes 8.0.0** adds config import via Kubernetes ConfigMaps, Secrets, and mounted volumes.

### Application configuration validation

Micronaut JSON Schema 2.0.0 adds a configuration validator for Micronaut applications. It is integrated with the Micronaut Maven Plugin and Micronaut Gradle Plugin and relies on Micronaut 5's ability to generate JSON Schema documents from `@ConfigurationProperties`.

Micronaut JSON Schema also updates `com.networknt:json-schema-validator` to **3.0.2**.

---

## Developer Experience and Tooling

### Micronaut AOT

**Micronaut AOT 3.0.0** adds an AOT diagnostics report, clearer documentation for AOT generator source layout and standard optimizers, and fixes around Logback AOT conversion and SLF4J provider setup.

### Test Resources

**Micronaut Test Resources 4.0.0** brings a major developer-experience upgrade, including:

- Binary protocol between client and server.
- Shared containers across multiple databases.
- New providers for Infinispan, Hazelcast, Pulsar, MinIO, SeaweedFS, Azurite, Couchbase, and WireMock.

The platform also manages **Testcontainers 2.0.5**, a major test-infrastructure upgrade.

### Control Panel

**Micronaut Control Panel 2.0.0** gets a fresh look and adds new panels for Cache, DataSource, Hibernate, Kafka Streams, Object Storage, Disabled Beans, and Metrics. It also adds support for authenticated and authorized access.

### OpenAPI

**Micronaut OpenAPI 7.0.0** includes many user-visible correctness improvements, including KSP2 fixes, method-level `@SecuritySchema` override behavior, `JsonAnyGetter` / `JsonAnySetter`, `JsonNode`, headers, byte arrays as binary, and URI template/path/query processing.

The platform continues to manage the OpenAPI generator at 7.0.0.

---

## Testing

Micronaut Test 5.0.0 updates the testing stack to:

- **JUnit 6.0.3**
- **Kotest 6.1.9**
- **Spock 2.4-groovy-5.0**
- **Mockito 5.23.0**
- **MockK 1.14.9**
- **REST Assured 6.0.0**
- **AssertJ 3.27.7**

JUnit 6 and REST Assured 6 are major testing-stack upgrades, and Spock is aligned with Groovy 5.

---

## Serialization and JSON

### Micronaut Serialization

Micronaut Serialization 3.0.0 now generates serializers and deserializers at build time with SourceGen, improving performance. The `@SerdeableGenerated` annotation declares the compile-time generated serde contract for a `@Serdeable` type.

Micronaut Serialization also adds:

- Broader format metadata support: pattern, shape, locale, timezone, lenient parsing, and radix.
- Serialization feature flags for nanosecond timestamps, zone IDs, unwrapped single-element arrays, and sorted map entries.
- Deserialization feature flags for single-value-as-array, case-insensitive properties, unknown enum handling, timestamp precision, and context time zone adjustment.
- Support for `@JsonEnumDefaultValue` with `@JsonFormat(with = READ_UNKNOWN_ENUM_VALUES_USING_DEFAULT_VALUE)`.

### Jackson 3

Micronaut Jackson Databind updates to **Jackson 3.1.3**. The Jackson 3 artifacts use the `tools.jackson.*` namespace. The platform also continues to manage `com.fasterxml.jackson.core:jackson-annotations` at 2.21 for compatibility where needed.

### XML

Micronaut Jackson XML is aligned with Micronaut 5 through **Micronaut Jackson XML 5.0.0**.

---

## Server Runtime

### Kotlin server support

Micronaut Kotlin updates to **Ktor 3.4.3**.

### Servlet

Micronaut Servlet 6.0.0 updates the supported servlet runtimes and improves runtime selection and lifecycle behavior. The platform manages:

- **Apache Tomcat JDBC 11.0.22**
- **Eclipse Jetty 12.1.8**

Micronaut Servlet also includes fixes for raw-query preservation with JDK `HttpExchange`, Jetty static-resource CORS handling, and WAR lifecycle behavior.

---

## Persistence

### Micronaut Data

Micronaut Data 5.0.1 adds geospatial support, SQL vector type mapping, and continued improvements to `@JsonView` support.

It also includes fixes around inherited JPA specification executor root-entity resolution and Jackson duality-view behavior.

### SQL

Micronaut SQL 7.0.1 adds:

- Runtime JDBC datasource credential updates without restarting the application.
- SQLite support.
- Unpooled datasource support.
- Oracle Session Program auto-configuration.
- Oracle UCP pool metadata.
- Oracle client name configuration from `micronaut.application.name`.
- Vert.x PostgreSQL PEM trust fixes.
- RxJava3 `PgPool` exposure.

The platform updates the SQL stack to:

- **Vert.x 5.0.12**
- **jOOQ 3.21.4**
- **Hibernate ORM 7.3.4.Final**
- **Hibernate Reactive 4.3.3.Final**
- **JDBI 3.53.0**
- **Oracle JDBC 23.26.2.0.0**
- **PostgreSQL JDBC 42.7.11**
- **MariaDB Driver 3.5.8**
- **Microsoft SQL Server JDBC 13.4.0.jre11**
- **MySQL Connector/J 9.7.0**
- **HikariCP 7.0.2**
- **Commons DBCP 2.14.0**
- **Tomcat JDBC 11.0.22**
- **Jakarta Persistence API 3.2.0**
- **H2 2.4.240**

### R2DBC

Micronaut R2DBC 7.0.1 adds Google Cloud SQL R2DBC PostgreSQL support and updates the R2DBC drivers:

- H2 `1.1.0.RELEASE`
- MariaDB `1.4.0`
- MSSQL `1.0.4.RELEASE`
- MySQL `1.4.2`
- Oracle `1.3.0`
- PostgreSQL `1.1.1.RELEASE`

It also includes Oracle R2DBC health-check fixes, kebab-case option normalization, and a fix for applications without `r2dbc-pool`.

### MongoDB

Micronaut MongoDB 6.0.1 updates the MongoDB Java Driver to **5.7.0** and adds `io.micronaut.mongodb:micronaut-mongo-coroutine` for Kotlin coroutine MongoDB driver support.

It also adds `MongoClientSettings` customization for client-side field-level encryption, encrypted-client health-check fixes, discriminator codec registration, and graceful shutdown improvements.

### EclipseStore

Micronaut EclipseStore 2.0.0 updates EclipseStore from 1.4.0 to **4.0.1** and adds Google Cloud Firestore storage target support.

Annotation mappers moved from `micronaut-eclipsestore-annotations` to the new `micronaut-eclipsestore-processor` module. Users should replace the annotation processor or Groovy `compileOnly` dependency accordingly.

### Redis

Micronaut Redis 7.0.0 adds Pub/Sub messaging support and updates Lettuce to **7.5.1.RELEASE**.

It also includes cache enhancements such as bulk get/put/invalidate, retry options, configurable namespace, top-level codecs, native-image serializer fixes, and cluster/pubsub fixes.

### Neo4j

Micronaut Neo4j 8.0.0 updates the Neo4j Java Driver to **6.1.0**.

---

## Database Migration

Micronaut 5 updates both database migration integrations to major new versions:

- **Micronaut Flyway 8.0.0** updates Flyway to **12.6.1**.
- **Micronaut Liquibase 7.0.0** updates Liquibase to **5.0.2**.

Users with custom Flyway or Liquibase extensions should review the upstream migration notes.

---

## Cloud

### Object Storage

Micronaut Object Storage 3.0.0 adds:

- Paginated listing.
- Bucket and container management APIs.
- Abstract presigned requests.
- Streaming upload support.
- Oracle Cloud known-length uploads via `UploadManager`.
- `ResourceLoader` support for object-storage URIs.
- Reactive object-storage operations.
- Local-storage hardening.

### Kubernetes

Micronaut Kubernetes 8.0.0 updates the Kubernetes Java Client to **26.0.0** and adds configuration import via Kubernetes ConfigMaps, Secrets, and mounted volumes.

### AWS

Micronaut AWS 5.0.0 updates:

- AWS SDK v2 to **2.44.7**
- AWS Lambda Java Serialization to **1.4.0**
- AWS Lambda Runtime Interface Client to **2.10.1**

It also adds config import support for AWS Parameter Store and AWS Secrets Manager.

### Azure

Micronaut Azure 6.0.0 updates:

- Azure SDK BOM to **1.3.6**
- Azure Cosmos to **4.80.0**
- Azure Functions Java Library to **3.3.0**

It also adds Azure Key Vault config import support.

### GCP

Micronaut GCP 6.0.0 updates:

- CloudEvents SDK to **4.0.2**
- Google Secret Manager to **2.91.0**
- Google Auth to **1.46.0**
- Pub/Sub to **1.150.1**
- Functions Framework API to **2.0.1**

It also adds Google Secret Manager config import support.

### Oracle Cloud

Micronaut Oracle Cloud 6.0.0 updates OCI SDK to **3.86.1**.

---

## Observability

### Tracing

Micronaut Tracing 8.0.0 updates to **OpenTelemetry 1.62.0** and adds OpenTelemetry R2DBC instrumentation, an OpenTelemetry Logback appender, resource attributes, and fixes around global OpenTelemetry, HTTP span kind/context handling, nested requests, and Zipkin dependencies.

The platform also manages OpenTelemetry Instrumentation **2.27.0**.

### Micrometer

Micronaut Micrometer 6.0.0 updates:

- Micrometer to **1.16.5**
- Micrometer Tracing to **1.6.5**
- Metrics Core to **4.2.38**
- Prometheus Pushgateway exporter to **1.6.1**
- Datasource Micrometer to **2.2.1**

It also adds streaming Prometheus scrape responses and clearer annotation-processor requirements for `@Timed` and `@Counted`.

### Logging

Micronaut Logging 2.0.0 updates Log4j to **2.25.4**. The platform also manages Logback **1.5.32** and SLF4J **2.0.17**.

---

## AI

### Micronaut MCP

Micronaut MCP 1.0.0 is included in the platform and updates the MCP Java SDK to **1.1.2**. It also includes eager initialization support and HTTP behavior fixes such as `GET /mcp` returning 405.

### Micronaut LangChain4j

Micronaut LangChain4j 2.0.0 updates LangChain4j to **1.15.0** and LangChain4j Community to **1.15.0-beta25**. It also includes fixes around PGVector stores with proxied datasources and disabled in-memory chat behavior.

---

## Validation and Security

### Validation

Micronaut Hibernate Validator 5.0.0 updates Hibernate Validator to **9.1.0.Final** and registers custom `ValueExtractor` beans in `ValidatorFactoryProvider`.

Micronaut Validation 5.0.0 is aligned with Micronaut 5 and the Jakarta Validation ecosystem.

### Security

Micronaut Security 5.0.0 updates Nimbus JOSE JWT to **10.9**.

The JSR 250 annotation mappers have moved to a new module, `io.micronaut.security:micronaut-security-processor`. Users must replace the annotation processor or Groovy `compileOnly` dependency accordingly.

Micronaut Security also adds a new security context API/SPI:

- `SecurityContext`
- `SecurityContextHolder`
- `SecurityContextSupplier`

Request-backed behavior is wired through the `SecurityFilter`.

Additional improvements include OAuth2/OIDC `prompt=create` support for user registration, a WebSocket state binder, static JWKS prefix fixes, blocking executor wrapping, and JWKS timeout logging improvements.

---

## Reactive Libraries

### Reactor

Micronaut Reactor 4.0.0 updates Reactor to **2025.0.5** and Micrometer Context Propagation to **1.2.1**.

### RxJava

Micronaut 5 no longer supports RxJava 2. Users who want to use RxJava should use Micronaut RxJava 3.

Micronaut RxJava3 4.0.0 is aligned with RxJava **3.1.12**.

---

## Analytics and Search

### OpenSearch

Micronaut OpenSearch 2.0.0 updates the OpenSearch Java Client to **3.8.0** and adds support for OpenSearch 3.

### Elasticsearch

Micronaut Elasticsearch 6.0.0 updates the Elasticsearch Java Client to **9.4.0**.

---

## APIs and Integration

### JAX-RS

Micronaut JAX-RS 5.0.0 updates to Jakarta REST API **4.0.0** and adds support for `@ConstrainedTo` and `ParamConverterProvider`.

### GraphQL

Micronaut GraphQL 5.0.0 updates:

- GraphQL Java to **26.0**
- GraphQL Java Extended Scalars to **24.0**

Malformed GraphQL JSON now returns HTTP 400.

### gRPC

Micronaut gRPC 5.0.0 adds `io.micronaut.grpc:micronaut-grpc-inprocess` to ease testing and updates:

- gRPC Java to **1.80.0**
- Protobuf to **4.34.1**
- gRPC Kotlin to **1.5.0**

It also adds configurable gRPC server executor support, reactive gRPC examples/docs, and client/server injection and resource resolver fixes.

### Spring

Micronaut Spring 6.0.0 updates to:

- Spring Boot **4.0.6**
- Spring Framework **7.0.7**

Spring Framework 7 and Spring Boot 4 are major upgrades, so applications using Micronaut Spring integration should review Spring compatibility and migration notes.

---

## Messaging

### Kafka

Micronaut Kafka 6.0.0 updates Apache Kafka to **4.2.0**.

The Kafka module receives enhancements including:

- Per-class consumer strategies.
- Kafka consumer bean scope.
- Listener IDs.
- Listener invocation scope.
- Optional AdminClient.
- Async Kafka client methods defaulting to the blocking executor.
- Graceful shutdown improvements.
- Retry and metrics fixes.

### RabbitMQ

Micronaut RabbitMQ 5.0.0 updates the RabbitMQ Java Client to **5.30.0**.

### NATS

Micronaut NATS 5.0.0 updates the NATS Java Client to **2.25.3**.

### JMS

Micronaut JMS 5.0.0 updates:

- ActiveMQ Classic to **6.2.5**
- ActiveMQ Artemis Jakarta client to **2.53.0**
- Apache Commons Pool to **2.13.1**

### MQTT

Micronaut MQTT 4.0.0 updates the HiveMQ MQTT Client to **1.3.14**.

### Pulsar

Micronaut Pulsar 3.0.0 updates Apache Pulsar Java Client to **4.2.1**.

---

## Views

Micronaut Views 6.0.0 updates:

- Soy to **2024-02-26**
- Handlebars to **4.5.0**
- JTE to **3.2.4**
- Thymeleaf to **3.1.5.RELEASE**
- Pebble to **4.1.1**

Turbo has moved to its own dependency, `io.micronaut.views:micronaut-views-turbo`.

Micronaut Views also adds HTMX integration and removes deprecated APIs.

---

## Miscellaneous Modules

### Email

Micronaut Email 3.0.0 updates:

- Mailjet to **6.0.1**
- Mailtrap to **1.2.0**
- Postmark to **1.13.0**

It also includes an email header encoding fix and a new `SendGridFactory`.

### ACME

Micronaut ACME 6.0.0 updates ACME4J to **5.1.0**.

### Cache

Micronaut Cache 6.0.0 updates:

- Caffeine to **3.2.4**
- Ehcache to **3.12.0**
- Hazelcast to **5.6.0**
- Infinispan to **16.1.4**

### Session

Micronaut Session 5.0.0 rewrites the session filter to request/response filter methods and includes fixes for custom context paths and session event listener registration.

### SourceGen

Micronaut SourceGen 2.0.0 underpins several Micronaut 5 build-time code-generation improvements, including generated serializers/deserializers in Micronaut Serialization. It also improves KotlinPoet generator behavior and broadens `RecordDef.toClassElement` support.

---

## Upgrade Guide

We have published an upgrade guide for moving applications to Micronaut Framework 5. Please review it carefully, especially if your application uses:

- RxJava 2
- Jackson Databind customizations
- JSR 250 security annotation processing
- EclipseStore annotation processing
- Spring integration
- Hibernate/JPA
- Kafka
- Testcontainers/Test Resources
- OpenAPI generation

---

## Next Steps

Please refer to the Micronaut documentation for details, try upgrading your applications, and report issues on GitHub.

Thanks to everyone who contributed to Micronaut 5. We look forward to your feedback!
