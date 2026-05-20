## GRADLE APPLICATIONS

### Java 25

If you build defines the [Java version compatibility](https://docs.gradle.org/current/userguide/java_plugin.html#toolchain_and_compatibility), set it to [Java 25 - Micronaut 5 Java baseline](https://micronaut.io/2026/04/27/micronaut-framework-5-0-with-java-25-baseline/).

### VERSION UPDATE

Set `micronautVersion ` property in `gradle.properties`.

`micronautVersion=5.0.0`

### UPDATE GRADLE TO 9.5
Micronaut framework 5 applications generated via the Micronaut CLI or [Micronaut Launch](https://launch.micronaut.io) use [Gradle 9.5.0](https://docs.gradle.org/9.5.0/release-notes.html). See the [Gradle 9.x upgrade guide](https://docs.gradle.org/current/userguide/upgrading_version_9.html).

### UPDATE MICRONAUT GRADLE PLUGINS TO 5.X
Update [Micronaut Gradle Plugin](https://micronaut-projects.github.io/micronaut-gradle-plugin/latest/) to `5.0.0`.

Replace:

```
plugins {
  id("io.micronaut.application") version “4.6.2”
```

With:

```
plugins {
  id("io.micronaut.application") version "5.0.0"
```

### Shadow Plugin
Update [Shadow](https://plugins.gradle.org/plugin/com.gradleup.shadow) plugin to `9.4.1`.

```
plugins {
  id("com.gradleup.shadow") version "9.4.1"
```

### Kotlin Plugins

Micronaut 5 updates to [Kotlin 2.3](https://micronaut.io/2026/04/28/micronaut-framework-5-0-supports-kotlin-2-3/). 

You will need to update the kotlin plugins you were using to compatible versions: 

```kotlin
plugins {
...
..
.
    id("org.jetbrains.kotlin.jvm") version "2.3.21"
    id("org.jetbrains.kotlin.plugin.allopen") version "2.3.21"
    id("com.google.devtools.ksp") version "2.3.7"
}
```


## MAVEN APPLICATIONS

#### VERSION UPDATE

Set `micronaut.version property` in `pom.xml`.
```xml
  <parent>
    <groupId>io.micronaut.platform</groupId>
    <artifactId>micronaut-parent</artifactId>
    <version>5.0.0</version>
  </parent>
  <properties>
   ...
    <micronaut.version>5.0.0</micronaut.version>
  </properties>
```

### SET SOURCE AND TARGET COMPATIBILITY TO 25
[Micronaut Framework 5.0 sets the Java baseline to 25](https://micronaut.io/2026/04/27/micronaut-framework-5-0-with-java-25-baseline/).

Set in `pom.xml` the following properties:

```xml
<properties>
...
    <jdk.version>25</jdk.version>
    <release.version>25</release.version>
...    
</properties>
```

## Nullability annotations. 

[Micronaut 5 adopts the JSpecify nullability annotations](https://micronaut.io/2026/05/02/micronaut-5-adoption-of-the-jspecify-nullability-annotations/).

## Jackson 3

With the release of Micronaut 5, [Micronaut Jackson Databind `micronaut-jackson-databind` uses Jackson 3](https://micronaut.io/2026/05/02/micronaut-5-adoption-of-the-jspecify-nullability-annotations/). 

## Security


The JSR 250 annotation mappers have been moved to a new module `micronaut-security-processor`. If you are using the `@RolesAllowed`, `@PermitAll`, or `@DenyAll` annotations, you will need to replace the annotation processor `micronaut-security-annotations` with `micronaut-security-processor`.

Maven
```xml
<annotationProcessorPaths>
    <path>
        <groupId>io.micronaut.security</groupId>
        <artifactId>micronaut-security-processor</artifactId>
    </path>
</annotationProcessorPaths>
```

Gradle

```kotlin
annotationProcessor("io.micronaut.security:micronaut-security-processor")

```

See [Micronaut Security Breaking Changes](https://micronaut-projects.github.io/micronaut-security/snapshot/guide/#breaks).

## Data

There has been a breaking change to the [Embedded Fields Naming Strategy](https://micronaut-projects.github.io/micronaut-data/snapshot/guide/#breaks) in Micronaut Data. If you are using embedded fields, you will need to annotate with `@MappedProperty` to continue using the old naming convention. 

For example: 

```java
@Embeddable
public class TrainingPlanUserId {

    @Relation(value = Relation.Kind.MANY_TO_ONE)
    @MappedProperty("id_training_plan_id")
    private final @Nullable TrainingPlan trainingPlan;

    @Relation(value = Relation.Kind.MANY_TO_ONE)
    @MappedProperty("id_user_id")
    private final @Nullable User user;
```

You can enable the previous embedded field naming strategy setting the system property `micronaut.data.embedded.naming.strategy=LEGACY`.

## Testcontainers
The Artifact id of Test containers dependencies has changed. For example, you should use `org.testcontainers:testcontainers-junit-jupiter` instead of `"org.testcontainers:junit-jupiter`. 

## Micronaut Views

[Turbo integration](https://micronaut-projects.github.io/micronaut-views/snapshot/guide/#turbo) has been moved to its own dependency. To use the Turbo integration, add the following dependency:

```xml
<dependency>
    <groupId>io.micronaut.views</groupId>
    <artifactId>micronaut-views-turbo</artifactId>
</dependency>
```

The annotation `@TurboView` has been renamed to `@TurboStreamView`.

## EclipseStore


EclipseStore annotation mappers have been moved from `micronaut-eclipsestore-annotations` to a new module `micronaut-eclipsestore-processor`.


Maven
```xml
<annotationProcessorPaths>
    <path>
        <groupId>io.micronaut.eclipsestore</groupId>
        <artifactId>micronaut-eclipsestore-processor</artifactId>
    </path>
</annotationProcessorPaths>
```

Gradle

```kotlin
annotationProcessor("io.micronaut.eclipsestore:micronaut-eclipsestore-processor")

```

See [Micronaut Eclipsestore Breaking Changes](https://micronaut-projects.github.io/micronaut-eclipsestore/snapshot/guide/#breaks).

## Removed Modules

### RxJava2
[Micronaut 5 no longer supports RxJava 2](https://micronaut.io/2026/04/30/micronaut-framework-5-0-drops-support-for-rxjava-2/).

### MicroStream
Micronaut 5 no longer supports MicroStream. Micronaut 5 users have the option to use [EclipseStore](https://micronaut-projects.github.io/micronaut-eclipsestore/latest/guide/)


# Breaking Changes


  - Micronaut Core Breaking Changes (https://docs.micronaut.io/snapshot/guide/#breaks)
  - Micronaut Micrometer Breaking Changes
    (https://micronaut-projects.github.io/micronaut-micrometer/snapshot/guide/#breaks)
  - Micronaut GraphQL Breaking Changes
    (https://micronaut-projects.github.io/micronaut-graphql/snapshot/guide/#breaks)
  - Micronaut Jackson XML Breaking Changes
    (https://micronaut-projects.github.io/micronaut-jackson-xml/snapshot/guide/#breaks)
  - Micronaut JAX-RS Breaking Changes
    (https://micronaut-projects.github.io/micronaut-jaxrs/snapshot/guide/#breaks)
  - Micronaut OpenAPI Breaking Changes
    (https://micronaut-projects.github.io/micronaut-openapi/snapshot/guide/#breaks)
  - Micronaut Serialization Breaking Changes
    (https://micronaut-projects.github.io/micronaut-serialization/snapshot/guide/#breaks)
  - Micronaut Servlet Breaking Changes
    (https://micronaut-projects.github.io/micronaut-servlet/snapshot/guide/#breaks)
  - Micronaut Spring Breaking Changes
    (https://micronaut-projects.github.io/micronaut-spring/snapshot/guide/#breaks)
  - Micronaut Platform BOM Breaking Changes
    (https://micronaut-projects.github.io/micronaut-platform/snapshot/guide/#breaks)
  - Micronaut AWS Breaking Changes
    (https://micronaut-projects.github.io/micronaut-aws/snapshot/guide/#breaks)
  - Micronaut Azure Breaking Changes
    (https://micronaut-projects.github.io/micronaut-azure/snapshot/guide/#breaks)
  - Micronaut Object Storage Breaking Changes
    (https://micronaut-projects.github.io/micronaut-object-storage/snapshot/guide/#breaks)
  - Micronaut Discovery Client Breaking Changes
    (https://micronaut-projects.github.io/micronaut-discovery-client/snapshot/guide/#breaks)
  - Micronaut GCP Breaking Changes
    (https://micronaut-projects.github.io/micronaut-gcp/snapshot/guide/#breaks)
  - Micronaut Oracle Cloud Breaking Changes
    (https://micronaut-projects.github.io/micronaut-oracle-cloud/snapshot/guide/#breaks)
  - Micronaut Tracing Breaking Changes
    (https://micronaut-projects.github.io/micronaut-tracing/snapshot/guide/#breaks)
  - Micronaut Data Breaking Changes
    (https://micronaut-projects.github.io/micronaut-data/snapshot/guide/#breaks)
  - Micronaut Cassandra Breaking Changes
    (https://micronaut-projects.github.io/micronaut-cassandra/snapshot/guide/#breaks)
  - Micronaut Coherence Breaking Changes
    (https://micronaut-projects.github.io/micronaut-coherence/snapshot/guide/#breaks)
  - Micronaut EclipseStore Breaking Changes
    (https://micronaut-projects.github.io/micronaut-eclipsestore/snapshot/guide/#breaks)
  - Micronaut MongoDB Breaking Changes
    (https://micronaut-projects.github.io/micronaut-mongodb/snapshot/guide/#breaks)
  - Micronaut Neo4j Breaking Changes
    (https://micronaut-projects.github.io/micronaut-neo4j/snapshot/guide/#breaks)
  - Micronaut Redis Breaking Changes
    (https://micronaut-projects.github.io/micronaut-redis/snapshot/guide/#breaks)
  - Micronaut SQL / JDBC Breaking Changes
    (https://micronaut-projects.github.io/micronaut-sql/snapshot/guide/#breaks)
  - Micronaut Problem+JSON Breaking Changes
    (https://micronaut-projects.github.io/micronaut-problem-json/snapshot/guide/#breaks)
  - Micronaut Kotlin Breaking Changes
    (https://micronaut-projects.github.io/micronaut-kotlin/snapshot/guide/#breaks)
  - Micronaut JMS Breaking Changes
    (https://micronaut-projects.github.io/micronaut-jms/snapshot/guide/#breaks)
  - Micronaut MQTT Breaking Changes
    (https://micronaut-projects.github.io/micronaut-mqtt/snapshot/guide/#breaks)
  - Micronaut RabbitMQ Breaking Changes
    (https://micronaut-projects.github.io/micronaut-rabbitmq/snapshot/guide/#breaks)
  - Micronaut Chatbots Breaking Changes
    (https://micronaut-projects.github.io/micronaut-chatbots/snapshot/guide/#breaks)
  - Micronaut Email Breaking Changes
    (https://micronaut-projects.github.io/micronaut-email/snapshot/guide/#breaks)
  - Micronaut Security Breaking Changes
    (https://micronaut-projects.github.io/micronaut-security/snapshot/guide/#breaks)
  - Micronaut Session Breaking Changes
    (https://micronaut-projects.github.io/micronaut-session/snapshot/guide/#breaks)
  - Micronaut Upgrade Breaking Changes
    (https://micronaut-projects.github.io/micronaut-upgrade/snapshot/guide/#breaks)
  - Micronaut Reactor Breaking Changes
    (https://micronaut-projects.github.io/micronaut-reactor/snapshot/guide/#breaks)
  - Micronaut Multitenancy Breaking Changes
    (https://micronaut-projects.github.io/micronaut-multitenancy/snapshot/guide/#breaks)
  - Micronaut RSS Breaking Changes
    (https://micronaut-projects.github.io/micronaut-rss/snapshot/guide/#breaks)
  - Micronaut Views Breaking Changes
    (https://micronaut-projects.github.io/micronaut-views/snapshot/guide/#breaks)
  - Micronaut Liquibase Breaking Changes
    (https://micronaut-projects.github.io/micronaut-liquibase/snapshot/guide/#breaks)
  - Micronaut Test Resources Breaking Changes
    (https://micronaut-projects.github.io/micronaut-test-resources/snapshot/guide/#breaks)
  - Micronaut Validation Breaking Changes
    (https://micronaut-projects.github.io/micronaut-validation/snapshot/guide/#breaks)

