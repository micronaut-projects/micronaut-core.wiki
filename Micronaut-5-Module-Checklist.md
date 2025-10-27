- [ ] Update to [Gradle 9.1](https://github.com/micronaut-projects/micronaut-problem-json/commit/62ca73e577dba6eb6fa94f50596d80709713dfcb)
- [ ] Update to the latest release of [Micronaut Gradle Build Plugin](https://github.com/micronaut-projects/micronaut-build/releases). E.g. [Update to 8.0.0-M4](https://github.com/micronaut-projects/micronaut-problem-json/commit/32d6582993c672007af4f14d1011ed5e22b4c87e)
- [ ] [Update to Kotlin 2.2.20](https://github.com/micronaut-projects/micronaut-problem-json/commit/5aeb2a9b7eefac4b11dc9e862adacbe272c5f55c). 
- [ ] [Use JUnit from Micronaut Test](https://github.com/micronaut-projects/micronaut-problem-json/commit/ab5ab058376146de21db5b7105b08eb15c696c69)
- [ ] Add [Junit Platform](https://github.com/micronaut-projects/micronaut-problem-json/commit/c794deeb4a1ccf162d56f1795da98a6368734a85)
- [ ] [Update baseline to 21](https://github.com/micronaut-projects/micronaut-problem-json/commit/f5e301fefdfb15d81cc73c2b3bd3a2b59a82d587)
- [ ] [Update GitHub Actions Java baselines](https://github.com/micronaut-projects/micronaut-problem-json/commit/d60e56e3075b1782d3061dd9f73aab2e05c385e0) and force [GraalVM GitHub Action to use 21](https://github.com/micronaut-projects/micronaut-problem-json/commit/be1e93abd59173dfad6d266b8a31adf72e272ced)
- [ ] [Update KSP Gradle Version to latest stable version](https://central.sonatype.com/artifact/com.google.devtools.ksp/com.google.devtools.ksp.gradle.plugin)
- [ ] If the module uses the shadow plugin, update it to the new shadow plugin. Instead of `gradle.plugin.com.github.johnrengelman:shadow`, it should be `com.gradleup.shadow:shadow-gradle-plugin`.
- [ ] [Failed to load JUnit Platform](https://github.com/micronaut-projects/micronaut-mqtt/pull/552/commits/ef67476afe819f4f472363ba0d84bbac80cf3d4f)
- [ ] If the module defines: 

```kotlin
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}
```

Remove it (we must not use toolchains).

- [ ] Kotlin `compilerOptions` instead of `jmvToolChain`. If the module defines: 

```kotlin
kotlin {
     jvmToolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}
```

Use instead: 

```kotlin
java {
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}

kotlin {
   compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_21
   }
}
```