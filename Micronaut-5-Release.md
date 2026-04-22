## JSpecify Nullability Annotations

Micronaut API have been migrated to the [JSpecify nullability annotations](https://jspecify.dev).

## Modules

### HTTP Server

#### Servlet

Undertow: 2.3.19.Final → 2.3.24.Final

Tomcat: 11.0.11 → 11.0.21

Managed-jetty: 12.1.2 → 12.1.8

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