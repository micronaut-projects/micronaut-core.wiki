{{TOC}}

## Languages' Baselines

Micronaut 5 updates to the following baselines: 
- [Java 25](https://micronaut.io/2026/04/27/micronaut-framework-5-0-with-java-25-baseline/)
- [Apache Groovy 5](https://micronaut.io/2026/04/28/micronaut-framework-5-0-supports-apache-groovy-5/)
- [Kotlin 2.3](https://micronaut.io/2026/04/28/micronaut-framework-5-0-supports-kotlin-2-3/)

## GraalVM
Micronaut 5 updates [GraalVM](https://graalvm.org) to 25.0.3.

## Core Changes

### Internals

The IoC container and compile-time infrastructure have received substantial work in Micronaut 5. Bean resolution, qualifier handling, replacement metadata, eager initialization, and runtime annotation processing were refined to reduce runtime work and improve predictability.

The bean context was reworked in several areas during the Micronaut 5 development cycle, including precomputed bean indexes, compile-time `@Replaces` handling, and broader bean context optimizations. Together, these changes continue Micronaut's focus on startup performance and low runtime overhead.


#### `@Priority` 

Micronaut 5 adds support for `jakarta.annotation.Priority`, mapping it to 
Micronaut's bean and HTTP filter ordering semantics.

### HTTP
On the HTTP side, [HTTP/3 support](https://docs.micronaut.io/snapshot/guide/#http3Server) on the Netty stack was promoted to stable. Micronaut 5 also includes a multipart/form handling refactor that introduces a lower-level, more server-independent form API and improves resource management in higher-level binders. See [Forms](https://docs.micronaut.io/snapshot/guide/#form), [Detailed Form API](https://docs.micronaut.io/snapshot/guide/#formCapable), and [File Uploads](https://docs.micronaut.io/snapshot/guide/#uploads).

### JSpecify Nullability Annotations

The framework APIs now embrace [nullability annotations](https://docs.micronaut.io/snapshot/guide/#nullabilityAnnotations) and specifically [JSpecify nullability annotations](https://docs.micronaut.io/snapshot/guide/#jspecify), with `@NullMarked` adoption across the codebase and stronger static analysis integration. The result is clearer API contracts, improved Kotlin interoperability, and better IDE feedback.

### Resilience and Context Propagation

In addition to the existing annotation-driven model documented in [Retry Advice](https://docs.micronaut.io/snapshot/guide/#retry), Micronaut 5 offers[programmatic retry](https://docs.micronaut.io/snapshot/guide/#_programmatic_retry) and [circuit breaker APIs](https://docs.micronaut.io/snapshot/guide/#_programmatic_circuit_breaker). This makes it possible to define typed retry and circuit breaker policies in code and reuse them for synchronous, reactive, and asynchronous flows.

## Configuration

### Configuration Support

Micronaut 5 supports config imports and a [`PropertySourceImporter ` SPI](https://docs.micronaut.io/snapshot/api/io/micronaut/context/env/PropertySourceImporter.html), enabling configuration loading from sources such as files, classpath locations, environment variables, config trees, and custom importer implementations. See [Importing Additional Configuration](https://docs.micronaut.io/snapshot/guide/#configImport), [Implementing a Custom PropertySourceImporter](https://docs.micronaut.io/snapshot/guide/#customPropertySourceImporter), and [Externalized Configuration with PropertySources](https://docs.micronaut.io/snapshot/guide/#propertySource).

This new approach deprecates the [Bootstrap Configuration](https://docs.micronaut.io/snapshot/guide/#bootstrap) support, which may be removed in Micronaut 6.


### Application Configuration Validation

A new module, [Micronaut JSON Schema configuration validator](https://micronaut-projects.github.io/micronaut-json-schema/snapshot/guide/#configurationValidator), eases application configuration validation and is integrated into the [Micronaut Maven Plugin](https://micronaut-projects.github.io/micronaut-maven-plugin/snapshot/examples/configuration-validation.html) and the [Micronaut Gradle Plugin](https://micronaut-projects.github.io/micronaut-gradle-plugin/5.0.0-M1/#configuration-validation).

This module relies on the capability introduced in Micronaut 5 to generate JSON Schema documents from `@ConfigurationProperties`.

---

## Validation 
[Micronaut Hibernate Validator](https://micronaut-projects.github.io/micronaut-hibernate-validator/snapshot/guide/) updates [Hibernate Validator](https://hibernate.org/validator/) to `9.1.0.Final`.

---

## Security
[Micronaut Security](https://micronaut-projects.github.io/micronaut-security/snapshot/guide/) updates [Nimbus JOSE JWT](https://connect2id.com/products/nimbus-jose-jwt) to `10.9`.

The JSR 250 annotation mappers have been moved to a new module `io.micronaut.security:micronaut-security-processor`.

New security context API/SPI was added: [SecurityContext](https://micronaut-projects.github.io/micronaut-security/snapshot/api/io/micronaut/security/context/SecurityContext.html), [SecurityContextHolder](https://micronaut-projects.github.io/micronaut-security/snapshot/api/io/micronaut/security/context/SecurityContextHolder.html), and [SecurityContextSupplier](https://micronaut-projects.github.io/micronaut-security/snapshot/api/io/micronaut/security/context/SecurityContextSupplier.html), with request-backed behavior wired through SecurityFilter.


## Test

- [JUnit](https://junit.org): 5.14.0 → 6.0.3
- [KoTest](https://kotest.io): 5.9.1 → 6.1.9
- [Spock](https://spockframework.org): 2.3-groovy-4.0 → 2.4-groovy-5.0
- [Mockito](https://site.mockito.org): 5.20.0 → 5.23.0
- [Mockk](https://mockk.io): 1.13.17 → 1.14.9
- [REST-assured](https://rest-assured.io): 5.5.6 → 6.0.0
- [AssertJ](https://assertj.github.io/doc/): 3.27.4 → 3.27.7

---

## Serialization

### Micronaut Serialization

 - [`@SerdeableGenerated`](https://micronaut-projects.github.io/micronaut-serialization/snapshot/api/io/micronaut/serde/annotation/SerdeableGenerated.html), a new annotation, declares the compile-time generated serde contract for a [`Serdeable`](https://micronaut-projects.github.io/micronaut-serialization/snapshot/api/io/micronaut/serde/annotation/Serdeable.html) type. 
  - Added broader format metadata support: pattern, shape, locale, timezone, lenient parsing, and radix. 
  - Added serialization feature flags for nanosecond timestamps, zone IDs, unwrapped single-element arrays, and sorted map entries.
  - Added deserialization feature flags for single-value-as-array, case-insensitive properties, unknown enum handling, timestamp precision, and context time zone adjustment.
  - Added support for `@JsonEnumDefaultValue` with `@JsonFormat(with = READ_UNKNOWN_ENUM_VALUES_USING_DEFAULT_VALUE)`

### Jackson 3

With the release of Micronaut 5, [Micronaut Jackson Databind (`micronaut-jackson-databind`) updates to Jackson 3](https://micronaut.io/2026/05/01/micronaut-framework-5-with-jackson-3/).

---

## Server

### Ktor
Micronaut Kotlin updates to [Ktor 3](https://ktor.io/changelog/3.0/).

### Servlet

Micronaut Servlet updates the following server runtime dependencies: 

- [Undertow](https://undertow.io) to `2.3.24.Final`
- [Apache Tomcat](https://tomcat.apache.org) to `11.0.21`
- [Eclipse Jetty](https://jetty.org) to `12.1.8`


---

## API

### JAX-RS
[Micronaut JAX-RS](https://micronaut-projects.github.io/micronaut-jaxrs/snapshot/guide/) updates to Jakarta REST API `4.0.0`.

---

## Persistence

### DATA
[Micronaut Data](https://micronaut-projects.github.io/micronaut-data/snapshot/guide/) adds [Geospatial Support](https://micronaut-projects.github.io/micronaut-data/snapshot/guide/#sqlGeospatial), [SQL Vector Type Mapping](https://micronaut-projects.github.io/micronaut-data/snapshot/guide/#sqlVectorType), and it continues to improve the [@JsonView](https://micronaut-projects.github.io/micronaut-data/snapshot/guide/#sqlJsonView) support.

### SQL

[Micronaut SQL](https://micronaut-projects.github.io/micronaut-sql/snapshot/guide/) adds the ability to [update JDBC datasource credentials at runtime without restarting the application](https://micronaut-projects.github.io/micronaut-sql/7.0.1-M2/guide/#jdbc-runtime-password-update), adds support for [SQLite](https://www.sqlite.org), [Oracle Session Program Auto-Configuration](https://micronaut-projects.github.io/micronaut-sql/7.0.1-M2/guide/#jdbc-connection-pools), and updates to the latest versions: 

- vertx: 4.5.24 → 5.0.11
- jooq: 3.19.18 → 3.21.2
- Hibernate-core: 6.6.49.Final → 7.3.2.Final
- jdbi3-core: 3.49.6 → 3.52.1
- ojdbc: 23.9.0.25.07 → 23.26.1.0.0
- postgresql: 42.7.8 → 42.7.10
- mariadb-driver: 3.5.6 → 3.5.8
- mssql-jdbc: 12.10.1.jre11 → 13.4.0.jre11
- Mysql-connector-j: 9.4.0 → 9.6.0
- Hikari: 6.3.3 → 7.0.2
- commons-dbcp2: 2.13.0 → 2.14.0
- Tomcat JDBC: 11.0.12 → 11.0.21
- Jakarta Persistence API: 3.1.0 → 3.2.0
- H2: 2.3.232 → 2.4.240

### R2DBC
[Micronaut R2DBC](https://micronaut-projects.github.io/micronaut-r2dbc/snapshot/guide/) adds Google Cloud SQL R2DBC PostgreSQL support, and it updates the R2DBC drivers, including H2 from `1.0.0` to  `1.1.0`, MariaDB from `1.3.0` to `1.4.0`, MSSQL from `1.0.3` to `1.0.4`, MySQL from `1.4.1` to `1.4.2`, PostgreSQL from `1.1.0` to `1.1.1`.

### MongoDB
[MongoDB Java Driver](https://github.com/mongodb/mongo-java-driver) upgrades from `4.11.5` -> `5.7.0`.

A new module, `io.micronaut.mongodb:micronaut-mongo-coroutine`, adds Kotlin coroutine MongoDB driver support.

### Eclipsestore

[Micronaut EclipseStore](https://micronaut-projects.github.io/micronaut-spring/snapshot/guide/) annotation mappers moved from `micronaut-eclipsestore-annotations ` to the new module `micronaut-eclipsestore-processor`. Users must replace the annotation processor or Groovy `compileOnly` dependency accordingly.

The module updates EclipseStore from `1.4.0` to [`4.0.1`](https://github.com/eclipse-store/store/releases/tag/4.0.1). It also adds Google Cloud Firestorm storage target support.

### Redis

[Micronaut Redis](https://micronaut-projects.github.io/micronaut-redis/snapshot/guide/) adds [Pub/Sub Messaging support](https://micronaut-projects.github.io/micronaut-redis/snapshot/guide/#pubsub), and it updates the [Lettuce Java Redis client](https://github.com/redis/lettuce) to `7.5.1`.

---

## Database Migration

### Liquibase
[Micronaut Liquibase](https://micronaut-projects.github.io/micronaut-liquibase/snapshot/guide/) updates to Liquibase `5.0.2`.

### Flyway

[Micronaut Flyway](https://micronaut-projects.github.io/micronaut-flyway/snapshot/guide/) updates to Flyway `12.6.1`.

---

## Cloud

### AWS

### Azure

### GCP

### Oracle

---

## AI

### Micronaut MCP

[Micronaut MCP](https://micronaut-projects.github.io/micronaut-mcp/snapshot/guide/) updates to [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) `1.1.2`.

### Micronaut Langchain4J

[Micronaut Langchain4j](https://micronaut-projects.github.io/micronaut-langchain4j/snapshot/guide/) updates to [Langchain4j](https://github.com/langchain4j/langchain4j) `1.15.0`.

---

## Reactive Libraries

### Micronaut Reactor

- Reactor BOM `2024.0.11` → `2025.0.5`
- `micrometer-context-propagation` `1.1.3` → `1.2.1`

### Micronaut RxJava

Micronaut 5 no longer supports RxJava 2. Micronaut 5 users willing to use RxJava should use [Micronaut RxJava 3](https://micronaut-projects.github.io/micronaut-rxjava3/snapshot/guide/).

## Logging

Micronaut Logging updates to Log4j [`2.25.4`](https://logging.apache.org/log4j/2.x/release-notes.html#release-notes-2-25-4)

## Micrometer

Third-Party Upgrades

- [Micrometer](https://github.com/micrometer-metrics/micrometer): 1.15.4 → 1.16.5
- micrometer-tracing: 1.5.4 → 1.6.5
- metrics-core: 4.2.37 → 4.2.38
- prometheus-metrics-exporter-pushgateway: 1.4.1 → 1.5.1
- datasource-micrometer: 1.2.0 → 2.2.1


### GraphQL
[Micronaut GraphQL](https://micronaut-projects.github.io/micronaut-graphql/snapshot/guide/) updates:

- [GraphQL Java](https://github.com/graphql-java/graphql-java) to `26.0`.
- [GraphQL Java Extended Scalars](https://github.com/graphql-java/graphql-java-extended-scalars) to `24.0`.

### gRPC

[Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/snapshot/guide/) adds the `io.micronaut.grpc:micronaut-grpc-inprocess` module to ease testing. It updates to:

- gRPC Java `1.80.0`.
- Protobuf `4.34.1`
- gRPC Kotlin `1.5.0`.

### NATS
[Micronaut NATS](https://micronaut-projects.github.io/micronaut-spring/nats/guide/) updates to:

- [NATS - Java Client](https://github.com/nats-io/nats.java) from `2.23.0` to `2.25.3`. 

### Neo4J
[Micronaut Neo4J](https://micronaut-projects.github.io/micronaut-neo4j/snapshot/guide/) updates to:

- The [Neo4j Java driver](https://github.com/neo4j/neo4j-java-driver) to `6.1.0`.

### Spring

[Micronaut Spring](https://micronaut-projects.github.io/micronaut-spring/snapshot/guide/) updates to
 
- Spring Boot: 3.5.11 → 4.0.5
- Spring: 6.2.16 → 7.0.7

## Views

## Analytics
### OpenSearch
[Micronaut OpenSearch](https://micronaut-projects.github.io/micronaut-opensearch/snapshot/guide/) updates the [OpenSearch Java client](https://github.com/opensearch-project/opensearch-java) to `3.8.0`.

### ElasticSearch
[Micronaut ElasticSearch](https://micronaut-projects.github.io/micronaut-elasticsearch/snapshot/guide/) updates the [ElasticSearch Java Client](https://github.com/elastic/elasticsearch-java) to `9.4.0`.

### JMX
### Micrometer

## Miscellaneous

### ACME
[Micronaut ACME](https://micronaut-projects.github.io/micronaut-acme/snapshot/guide/) [updates to ACMEJ](https://github.com/shred/acme4j) `5.1.0`. 

### Cache
It updates: 
- [Caffeine](https://github.com/ben-manes/caffeine) to `3.2.4`.
- [Ehcache](https://www.ehcache.org) to `3.12.0`.
- [Hazelcast](https://hazelcast.com/developers/clients/java/) to `5.6.0`.
- [Infinispan](https://infinispan.org) to `16.1.4`.

## Messaging

### Kafka
[Micronaut Kafka](https://micronaut-projects.github.io/micronaut-kafka/snapshot/guide/) updates to [Apache Kafka](https://github.com/apache/kafka) `4.2.0`.

### RABBITMQ
[Micronaut RabbitMQ](https://micronaut-projects.github.io/micronaut-rabbitmq/snapshot/guide/) updates the [RabbitMQ Java client](https://github.com/rabbitmq/rabbitmq-java-client) to `5.30.0`.

### JMS

It updates: 

- ActiveMQ Classic from `6.1.6` to `6.2.5`.
- ActiveMQ Artemis Jakarta client from `2.41.0` to `2.53.0`.
- Apache Commons Pool from `2.12.1` to `2.13.1`.

### MQTT
It updates the HiveMQ MQTT Client from `1.3.10` to `1.3.14`.

### Pulsar

It updates [Apache Pulsar](https://github.com/apache/pulsar) Java Client from `3.3.9` to `4.2.1`.
