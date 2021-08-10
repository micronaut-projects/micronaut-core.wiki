## Overview
Below is a categorized representation of Micronaut's current high level roadmap.  As this roadmap evolves additional information related to priorities and in progress status will be included.

## Core

* Better Error Messages for Missing Beans
* More Compilation Time Checking 
* Bean Import (JSR-330 import delivered in 3.0.0, need to work on Spring/CDI import)
* Future standards support (CDI / MicroProfile) 
* Scala Support
* Native Kotlin Compiler
* Compiler optimizations 
* GraalVM improvements
* Android 
* Build Time JSON / Jackson Replacment

## API

* gRPC Kotlin Integration
* RSocket Support
* Higher Level GraphQL Support (Netflix DGS / MicroProfile GraphQL)
* Full JAX-RS Implementation

## Build Tooling

* Removal of Shadow/Shade Plugins
* Improved Hot Reloading
* Broader Integration with Cloud Deployment
* Build Time JAR Optimization (Remove unused beans, config etc.)
* Compilation Time Checking of Config

## Data

* Micronaut Data Document Database Support
  * MongoDB, Amazon DocumentDB, Microsoft Cosmos DB
* Micronaut Data Graph
  * Neo4j 
* Micronaut Data Non-Document NoSQL
  * Cassandra, BigTable, Redis, (Dynamodb?)
* Dynamic Query Support

## Security

* JAAS
* Kerberos
* CAS
* Crypto
* Improve X.509 Support

## Messaging

* [JMS](https://github.com/micronaut-projects/micronaut-jms/)
* [Pulsar](https://github.com/micronaut-projects/micronaut-pulsar/)
* OpenDDS
* Kinesis 

## Build And Tooling
* [VS Code Plugin](https://marketplace.visualstudio.com/items?itemName=oracle-labs-graalvm.micronaut)

## Cloud
* Kubernetes Operators Framework
* Better HashiCorp Vault Support 
* AWS X-Ray
* Better Azure Support
* GCP Metadata Server for distributed config
* Improved DataSource Config For Google Functions/GCR

## Parking Lot
