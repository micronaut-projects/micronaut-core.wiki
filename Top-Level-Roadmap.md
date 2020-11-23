## Overview
Below is a categorized representation of Micronaut's current high level roadmap.  As this roadmap evolves additional information related to priorities and in progress status will be included.

## Core

* Bean Import
* Future standards support (CDI / MicroProfile) 
* Scala Support
* Native Kotlin Compiler
* Compiler optimizations 
* GraalVM improvements
* Android 

## Data

* Micronaut Data Document Database Support
  * MongoDB, Amazon DocumentDB, Microsoft Cosmos DB
* Micronaut Data Graph
  * Neo4j 
* Micronaut Data Non-Document NoSQL
  * Cassandra, BigTable, Redis, (Dynamodb?)
* Micronaut Data R2DBC ([v2.2.0](https://github.com/micronaut-projects/micronaut-core/wiki/Upcoming-Features-and-Improvements#micronaut-v220))
* Dynamic Query Support

## Security
* JAAS
* Kerberos
* CAS
* Crypto
* Client Credentials Grant ([v2.2.0](https://github.com/micronaut-projects/micronaut-core/wiki/Upcoming-Features-and-Improvements#micronaut-v220))
* Improve X.509 Support

## Integration With Other Microservice Frameworks
* Micronaut Helidon
  * Security components
  * Tracing
  * DB Client

## Messaging
* JMS
* Pulsar
* OpenDDS
* MQTT ([v2.2.0](https://github.com/micronaut-projects/micronaut-core/wiki/Upcoming-Features-and-Improvements#micronaut-v220))
* Kinesis 

## Build And Tooling
* Gradle plugin ([v2.1.0](https://github.com/micronaut-projects/micronaut-core/wiki/Upcoming-Features-and-Improvements#micronaut-v210))
* VS Code Plugin
* Kotlin DSL For Gradle ([v2.2.0](https://github.com/micronaut-projects/micronaut-core/wiki/Upcoming-Features-and-Improvements#micronaut-v220))
* Improved Maven Plugin ([v2.2.0](https://github.com/micronaut-projects/micronaut-core/wiki/Upcoming-Features-and-Improvements#micronaut-v220))

## Cloud
* Oracle Cloud Function ([v2.1.0](https://github.com/micronaut-projects/micronaut-core/wiki/Upcoming-Features-and-Improvements#micronaut-v210))
* Better HashiCorp Vault Support 
* AWS X-Ray
* Native-image for Azure?
* Kubernetes Operators
* Istio
* GCP Metadata Server for distributed config
* Improved DataSource Config For Google Functions/GCR