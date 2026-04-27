## Example PR

This [pull request](https://github.com/micronaut-projects/micronaut-picocli/pull/481/files) highlights most of the changes required in the checklist

## Checklist

- [ ] Root `build.gradle` should add: 

```kotlin
plugins {
    id "io.micronaut.build.internal.parent"
}
```

not: 

```kotlin
plugins {
    id 'io.micronaut.build.internal.docs'
    id 'io.micronaut.build.internal.quality-reporting'
}
```

- [ ] Update to [Gradle 9.1](https://github.com/micronaut-projects/micronaut-problem-json/commit/62ca73e577dba6eb6fa94f50596d80709713dfcb)
- [ ] Update to the latest release of [Micronaut Gradle Build Plugin](https://github.com/micronaut-projects/micronaut-build/releases). 
- [ ] [Update to Kotlin 2.3](https://github.com/micronaut-projects/micronaut-problem-json/commit/5aeb2a9b7eefac4b11dc9e862adacbe272c5f55c). 
- [ ] [Use JUnit from Micronaut Test](https://github.com/micronaut-projects/micronaut-problem-json/commit/ab5ab058376146de21db5b7105b08eb15c696c69)
- [ ] Add [Junit Platform](https://github.com/micronaut-projects/micronaut-problem-json/commit/c794deeb4a1ccf162d56f1795da98a6368734a85)
- [ ] [Update baseline to 25](https://github.com/micronaut-projects/micronaut-problem-json/commit/f5e301fefdfb15d81cc73c2b3bd3a2b59a82d587)
- [ ] [Update GitHub Actions Java baselines](https://github.com/micronaut-projects/micronaut-problem-json/commit/d60e56e3075b1782d3061dd9f73aab2e05c385e0) and force [GraalVM GitHub Action to use 25](https://github.com/micronaut-projects/micronaut-problem-json/commit/be1e93abd59173dfad6d266b8a31adf72e272ced)
- [ ] [Update KSP Gradle Version to latest stable version](https://central.sonatype.com/artifact/com.google.devtools.ksp/com.google.devtools.ksp.gradle.plugin)
- [ ] If the module uses the shadow plugin, update it to the new shadow plugin. Instead of `gradle.plugin.com.github.johnrengelman:shadow`, it should be `com.gradleup.shadow:shadow-gradle-plugin`.
- [ ] [Failed to load JUnit Platform](https://github.com/micronaut-projects/micronaut-mqtt/pull/552/commits/ef67476afe819f4f472363ba0d84bbac80cf3d4f)


- [ ] If the module defines: 

```kotlin
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}
```

Use instead: 

```kotlin
java {
    sourceCompatibility = JavaVersion.VERSION_25
    targetCompatibility = JavaVersion.VERSION_25
}
```
- [ ] Kotlin `compilerOptions` instead of `jmvToolChain`. If the module defines: 

```kotlin
kotlin {
     jvmToolchain {
        languageVersion.set(JavaLanguageVersion.of(25))
    }
}
```

Use instead: 

```kotlin
kotlin {
   compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_25
   }
}
```


An even better alternative is to remove it (we must not use toolchains).

- Use instead:

[eg](https://github.com/micronaut-projects/micronaut-picocli/pull/481/commits/84334f5aba6573e5951932cc148c4826508d39df)
for Java baseline : plugin-> id "io.micronaut.build.internal.java-base"
for kotlin baseline : plugin -> id "io.micronaut.build.internal.kotlin-base" 

- [ ] if the build fails test compilation, most likely tests were accidentally using JUnit 4 annotations or assertions. Use JUnit 5 : [change test imports](https://github.com/micronaut-projects/micronaut-picocli/pull/481/commits/51f341f783a04c6173b29dd7917a1bf810260e92)

- In order to use the default Groovy, Micronaut Docs, Micronaut Test, Micronaut Logging, Spock, JUnit versions remove from `gradle/libs.versions.toml`:

```diff
-micronaut-docs = "3.0.0"
-micronaut-test = "4.9.0"
-groovy = "4.0.13"
-spock = "2.3-groovy-4.0"
-junit5 = "5.14.0"
 kotlin = "2.2.21"
-micronaut-logging = "1.7.1"
```
- Java 25 introduces [java.lang.IO](http://java.lang.io/), so if a Groovy test uses `@ExecuteOn(IO)` it will fail compilation even with a static import.

## JSpecify

Micronaut 5 modules should replace Micronaut Nullability annotations with JSpecify Nullability annotations. 
We need to replace usages of `io.micronaut.core.annotation.Nullable` with `org.jspecify.annotations.Nullable` and usages of `io.micronaut.core.annotation.NonNull` with `org.jspecify.annotations.NonNull`

### Full Qualified Types

When specifying the full qualified type, with Micronaut nullability annotations you could have:

```java
public ReadBuffer adapt(@NonNull io.micronaut.core.io.buffer.ByteBuffer<?> buffer) {
```

With JSpecify you need to have:

```java
public ReadBuffer adapt(io.micronaut.core.io.buffer.@NonNull ByteBuffer<?> buffer) {
Inner classes
```

For inner classes, Micronaut annotations you could do:

```java
public FileChangedEvent(@NonNull Path path, @NonNull WatchEvent.Kind eventType) {
```

With JSpecify, you will need to do:

```java
public FileChangedEvent(@NonNull Path path, WatchEvent.@NonNull Kind eventType) {
```


### Using JUNIT with Micronaut Build

Instead of doing 

```kotlin
micronautBuild {
    testFramework = io.micronaut.build.TestFramework.JUNIT5
}
```

do

```kotlin
micronautBuild {
    testFramework = io.micronaut.build.TestFramework.JUNIT6
}
```


### Update to Jackson 3

`micronaut-jackson-databind` using Jackson 3. Check [Jackson3 upgrade guide](https://github.com/FasterXML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md) or [Jackson 3 release notes](https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.0). 

You can also use the Upgrade from [Jackson 2 to Jackson 3 open rewrite recipe](https://docs.openrewrite.org/recipes/java/jackson/upgradejackson_2_3). 

```kotlin
plugins {
...
    id("org.openrewrite.rewrite")
}
repositories {
    mavenCentral()
}
rewrite {
    activeRecipe("org.openrewrite.java.jackson.UpgradeJackson_2_3")
}
dependencies {
    rewrite("org.openrewrite.recipe:rewrite-jackson:1.11.0")
    compileOnly("tools.jackson.core:jackson-databind:2.17.2")
```

- Replace `com.fasterxml.jackson.databind.annotation.JsonDeserialize` with `tools.jackson.databind.annotation.JsonDeserialize`.
- Replace `tools.jackson.databind.annotation.JsonPOJOBuilder` with `tools.jackson.databind.annotation.JsonPOJOBuilder`.
- Replace `com.fasterxml.jackson.databind.JsonNode` with `tools.jackson.databind.JsonNode`
- Replace `com.fasterxml.jackson.databind.node.JsonNodeFactory` with `tools.jackson.databind.node.JsonNodeFactory`
- Replace `com.fasterxml.jackson.databind.node.ObjectNode` with `tools.jackson.databind.node.ObjectNode`
- Replace `com.fasterxml.jackson.databind.ObjectMapper` with `tools.jackson.databind.ObjectMapper`
- Replace `com.fasterxml.jackson.databind.PropertyNamingStrategies` with `tools.jackson.databind.PropertyNamingStrategies`
- Replace `com.fasterxml.jackson.core.JsonParser` with `tools.jackson.core.JsonParser`.
- Replace `com.fasterxml.jackson.core.JsonToken` with `tools.jackson.core.JsonToken`.
- Replace `com.fasterxml.jackson.core.JsonFactory` with `tools.jackson.core.json.JsonFactory`
- Replace `com.fasterxml.jackson.core.StreamWriteFeature` with `tools.jackson.core.StreamWriteFeature`.
- Replace `com.fasterxml.jackson.core.json.JsonReadFeature` with `tools.jackson.core.json.JsonReadFeature`.
- Replace `com.fasterxml.jackson.core.json.JsonWriteFeature` with `tools.jackson.core.json.JsonWriteFeature`. 
- Replace `com.fasterxml.jackson.core.JsonFactoryBuilder` with `tools.jackson.core.json.JsonFactoryBuilder`.
- Replace `com.fasterxml.jackson.databind.ser.impl.SimpleFilterProvider`. with `tools.jackson.databind.ser.std.SimpleFilterProvider`

- Replace `com.fasterxml.jackson.core.JsonGenerator` with `tools.jackson.core.JsonGenerator`. 
- Replace `com.fasterxml.jackson.databind.jsonFormatVisitors.JsonObjectFormatVisitor` with `tools.jackson.databind.jsonFormatVisitors.JsonObjectFormatVisitor`.
- Replace `com.fasterxml.jackson.databind.ser.BeanPropertyWriter` with `tools.jackson.databind.ser.BeanPropertyWriter`.
- Replace `com.fasterxml.jackson.databind.ser.PropertyFilter` with `tools.jackson.databind.ser.PropertyFilter`.
- Replace `com.fasterxml.jackson.databind.ser.PropertyWriter` with `tools.jackson.databind.ser.PropertyWriter`.

**exceptions**
- Somes instances of `com.fasterxml.jackson.core.JsonParseException` are now `tools.jackson.core.JacksonException`.
- `com.fasterxml.jackson.databind.JsonMappingException` (root for databind exceptions) becomes `tools.jackson.databind.DatabindException`
- `com.fasterxml.jackson.core.JsonProcessingException` becomes `tools.jackson.core.JacksonException`
- `com.fasterxml.jackson.databind.exc.InvalidFormatException` becomes `tools.jackson.databind.exc.InvalidFormatException`

Internal Micronaut Jackson Classes: 

- `io.micronaut.jackson.env.JsonPropertySourceLoader` -> `io.micronaut.jackson.core.env.JsonPropertySourceLoader`