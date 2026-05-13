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

### HTTP
On the HTTP side, [HTTP/3 support](https://docs.micronaut.io/snapshot/guide/#http3Server) on the Netty stack was promoted to stable. Micronaut 5 also includes a multipart/form handling refactor that introduces a lower-level, more server-independent form API and improves resource management in higher-level binders. See [Forms](https://docs.micronaut.io/snapshot/guide/#form), [Detailed Form API](https://docs.micronaut.io/snapshot/guide/#formCapable), and [File Uploads](https://docs.micronaut.io/snapshot/guide/#uploads).

### JSpecify Nullability Annotations

The framework APIs now embrace [nullability annotations](https://docs.micronaut.io/snapshot/guide/#nullabilityAnnotations) and specifically [JSpecify nullability annotations](https://docs.micronaut.io/snapshot/guide/#jspecify), with `@NullMarked` adoption across the codebase and stronger static analysis integration. The result is clearer API contracts, improved Kotlin interoperability, and better IDE feedback.

### Resilience and Context Propagation

In addition to the existing annotation-driven model documented in [Retry Advice](https://docs.micronaut.io/snapshot/guide/#retry), Micronaut 5 offers[programmatic retry](https://docs.micronaut.io/snapshot/guide/#_programmatic_retry) and [circuit breaker APIs](https://docs.micronaut.io/snapshot/guide/#_programmatic_circuit_breaker). This makes it possible to define typed retry and circuit breaker policies in code and reuse them for synchronous, reactive, and asynchronous flows.

### Configuration Support

Micronaut 5 supports config imports and a [`PropertySourceImporter ` SPI](https://docs.micronaut.io/snapshot/api/io/micronaut/context/env/PropertySourceImporter.html), enabling configuration loading from sources such as files, classpath locations, environment variables, config trees, and custom importer implementations. See [Importing Additional Configuration](https://docs.micronaut.io/snapshot/guide/#configImport), [Implementing a Custom PropertySourceImporter](https://docs.micronaut.io/snapshot/guide/#customPropertySourceImporter), and [Externalized Configuration with PropertySources](https://docs.micronaut.io/snapshot/guide/#propertySource).

This new approach deprecates the [Bootstrap Configuration](https://docs.micronaut.io/snapshot/guide/#bootstrap) support, which may be removed in Micronaut 6.

### `@Priority` 

Micronaut 5 adds support for `jakarta.annotation.Priority`, mapping it to 
Micronaut's bean and HTTP filter ordering semantics.

## Jackson 3

With the release of Micronaut 5, [Micronaut Jackson Databind (`micronaut-jackson-databind`) updates to Jackson 3](https://micronaut.io/2026/05/01/micronaut-framework-5-with-jackson-3/).

## Server

### Ktor

Micronaut Kotlin updates to [Ktor 3](https://ktor.io/changelog/3.0/).

### Servlet


Micronaut Servlet updates: 

- Jetty from `12.1.2` to `12.1.8`
- Tomcat from `11.0.11` to `11.0.21`
- Undertow from `2.3.19.Final` to `2.3.24.Final`


## Application Configuration Validation

A new module, [Micronaut JSON Schema configuration validator](https://micronaut-projects.github.io/micronaut-json-schema/snapshot/guide/#configurationValidator), eases application configuration validation and is integrated into the [Micronaut Maven Plugin](https://micronaut-projects.github.io/micronaut-maven-plugin/snapshot/examples/configuration-validation.html) and the [Micronaut Gradle Plugin](https://micronaut-projects.github.io/micronaut-gradle-plugin/5.0.0-M1/#configuration-validation).

This module relies on the capability introduced in Micronaut 5 to generate JSON Schema documents from `@ConfigurationProperties`.

## Serialization

 - [`@SerdeableGenerated`](https://micronaut-projects.github.io/micronaut-serialization/snapshot/api/io/micronaut/serde/annotation/SerdeableGenerated.html), a new annotation, declares the compile-time generated serde contract for a [`Serdeable`](https://micronaut-projects.github.io/micronaut-serialization/snapshot/api/io/micronaut/serde/annotation/Serdeable.html) type. 
  - Added broader format metadata support: pattern, shape, locale, timezone, lenient parsing, and radix. 
  - Added serialization feature flags for nanosecond timestamps, zone IDs, unwrapped single-element arrays, and sorted map entries.
  - Added deserialization feature flags for single-value-as-array, case-insensitive properties, unknown enum handling, timestamp precision, and context time zone adjustment.
  - Added support for `@JsonEnumDefaultValue` with `@JsonFormat(with = READ_UNKNOWN_ENUM_VALUES_USING_DEFAULT_VALUE)`

## Test

- [JUnit](https://junit.org): 5.14.0 → 6.0.3
- [KoTest](https://kotest.io): 5.9.1 → 6.1.9
- [Spock](https://spockframework.org): 2.3-groovy-4.0 → 2.4-groovy-5.0
- [Mockito](https://site.mockito.org): 5.20.0 → 5.23.0
- [Mockk](https://mockk.io): 1.13.17 → 1.14.9
- [REST-assured](https://rest-assured.io): 5.5.6 → 6.0.0
- [AssertJ](https://assertj.github.io/doc/): 3.27.4 → 3.27.7


## Modules

### HTTP Server

#### Servlet

Undertow: 2.3.19.Final → 2.3.24.Final

Tomcat: 11.0.11 → 11.0.21

Managed-jetty: 12.1.2 → 12.1.8

### Validation 

Micronaut Hibernate validator updates Hibernate Validator from `8.0.2.Final` to `9.1.0.Final`.

### Persistence


#### SQL

[Micronaut SQL](https://micronaut-projects.github.io/micronaut-sql/latest/guide/) adds the ability to [update JDBC datasource credentials at runtime without restarting the application](https://micronaut-projects.github.io/micronaut-sql/7.0.1-M2/guide/#jdbc-runtime-password-update), adds support for [SQLite](https://www.sqlite.org), [Oracle Session Program Auto-Configuration](https://micronaut-projects.github.io/micronaut-sql/7.0.1-M2/guide/#jdbc-connection-pools), and updates to the latest versions: 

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


#### MongoDB

[MongoDB Java Driver](https://github.com/mongodb/mongo-java-driver) upgrades from `4.11.5` -> `5.7.0`.

#### Eclipsestore

The module updates EclipseStore from `1.4.0` to [`4.0.1`](https://github.com/eclipse-store/store/releases/tag/4.0.1). It adds Google Cloud Firestore storage target support.


### Cloud

#### AWS

#### Azure

#### GCP

#### Oracle



### Reactive Libraries

#### Micronaut Reactor

- Reactor BOM `2024.0.11` → `2025.0.5`
- `micrometer-context-propagation` `1.1.3` → `1.2.1`

#### Micronaut RxJava

Micronaut 5 no longer supports RxJava 2. Micronaut 5 users willing to use RxJava should use [RxJava 3](https://micronaut-projects.github.io/micronaut-rxjava3/latest/guide/).

### Logging

Micronaut Logging updates to Log4j [`2.25.4`](https://logging.apache.org/log4j/2.x/release-notes.html#release-notes-2-25-4)

### Micrometer

Third-Party Upgrades

- [Micrometer](https://github.com/micrometer-metrics/micrometer): 1.15.4 → 1.16.5
- micrometer-tracing: 1.5.4 → 1.6.5
- metrics-core: 4.2.37 → 4.2.38
- prometheus-metrics-exporter-pushgateway: 1.4.1 → 1.5.1
- datasource-micrometer: 1.2.0 → 2.2.1


### Cache

It updates: 

- Caffeine from `3.2.1` to `3.2.4`.
- Ehcache from `3.10.8` to `3.12.0`.
- Hazelcast from `5.3.7` to `5.6.0`.
- Infinispan from `15.2.4.Final` to `16.1.4`.

### JMS

It updates: 

- ActiveMQ Classic from `6.1.6` to `6.2.5`.
- ActiveMQ Artemis Jakarta client from `2.41.0` to `2.53.0`.
- Apache Commons Pool from `2.12.1` to `2.13.1`.

### GraphQL

- GraphQL Java `22.4` -> `26.0.`
- GraphQL Java Extended Scalars `22.0` -> `24.0.`

### MQTT

It updates the HiveMQ MQTT Client from `1.3.10` to `1.3.14`.

### Pulsar

It updates [Apache Pulsar](https://github.com/apache/pulsar) Java Client from `3.3.9` to `4.2.1`.

### gRPC

- gRPC Java `1.75.0` -> `1.80.0`
- Protobuf `3.25.8` -> `4.34.1`
- gRPC Kotlin `1.4.3` -> `1.5.0`

### Spring

[Micronaut Spring](https://micronaut-projects.github.io/micronaut-spring/latest/guide/) updates to
 
- Spring Boot: 3.5.11 → 4.0.5
- Spring: 6.2.16 → 7.0.7