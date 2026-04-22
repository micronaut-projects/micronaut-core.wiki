Micronaut 5 updates the supported languages to the following baselines: 

- Java 25
- [Apache Groovy 5](https://groovy-lang.org)
- [Kotlin 2.3](https://kotlinlang.org/docs/whatsnew23.html)

## JSpecify Nullability Annotations

Micronaut API have been migrated to the [JSpecify nullability annotations](https://jspecify.dev).

## Modules

### HTTP Server

#### Servlet

Undertow: 2.3.19.Final → 2.3.24.Final

Tomcat: 11.0.11 → 11.0.21

Managed-jetty: 12.1.2 → 12.1.8

### Persistence

#### SQL

[Micronaut SQL](https://micronaut-projects.github.io/micronaut-sql/latest/guide/) adds the ability to [update JDBC datasource credentials at runtime without restarting the application](https://micronaut-projects.github.io/micronaut-sql/7.0.1-M2/guide/#jdbc-runtime-password-update), adds support for [SQLite](https://www.sqlite.org), [Oracle Session Program Auto-Configuration](https://micronaut-projects.github.io/micronaut-sql/7.0.1-M2/guide/#jdbc-connection-pools), and it updates to the latest versions: 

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

### Spring

[Micronaut Spring](https://micronaut-projects.github.io/micronaut-spring/latest/guide/) updates to
 
- Spring Boot: 3.5.11 → 4.0.5
- Spring: 6.2.16 → 7.0.7