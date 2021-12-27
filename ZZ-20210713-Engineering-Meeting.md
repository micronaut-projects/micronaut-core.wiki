**Date:** July 13th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ Andriy Dmytruk
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Iván
+ Returned from vacation
+ Upgraded the Micronaut Acme module to be compatible with 3
+ GraalVM Builds are failing because the GraalVM branch is referencing a jdk that doesn't exist so I fixed that
  + Micronaut 2.5 is compatible with the GraalVM that is about to be released
  + Micronaut 3 GraalVM is failing because we haven't updated the native image stuff for project Reactor
+ Will be looking to upgrade additional modules

#### Denis
+ Still working on finishing the PR with class generation and hoping it will be done Wednesday or today
+ Also looking at some R2DBC stuff because a problem was reported with the Oracle drive
  + *Graeme*: The Oracle driver seems to be broken with native image and I don't think that is due to R2DBC stuff

#### Cédric
+ I'm am continuing to work on the GraalVM build plugins
+ I have started working on the GraalVM Maven plugins

#### Sergio
+ I have been working on the guides
  + Currently published guides are using 2.5.8
  + I had to ignore several tests on the CI that are using a scenario similar to one that I want to discuss later
+ I have also been working on moving the guides to 3.0.x and just found a few issues
+ We have changed cookies to set the secure attribute to true by default
+ I also opened this issue for `@Named`
  + https://github.com/micronaut-projects/micronaut-core/issues/5743
+ Discussion around emitting a close bracket if an open bracket was sent: https://github.com/micronaut-projects/micronaut-core/pull/5736

#### Andriy
+ I have been working on the HTTP Client Introduction advice
  + I have a question about Query Value formats
+ *Team discussed if a template is needed for new enhancements to the framework*

#### Graeme
+ I have been working on upgrading Micronaut SQL
+ I Also upgraded the H2 dependency with the breaking change
+ Working on the R2DBC module upgrade
+ Someone from Oracle discovered a security issues that I've created a draft advisory about that:
  + https://github.com/micronaut-projects/micronaut-core/security/advisories/GHSA-cjx7-399x-p2rj
  + I think we should backport this issue to 2.4

#### Burt
+ I'm working on guides
  + I think I'm good of the Kafka guide
  + Working on the Oracle Cloud Streaming guide next

#### James
+ I did an upgrade of the Micronaut Kotlin project which is currently waiting on a patch release of Kotlin
+ I spent a lot of time getting Micronaut RabbitMQ upgraded
+ I'm pretty far along in the process of getting Micronaut Groovy upgraded
+ I will be working on getting Micronaut Test upgraded to work with Micronaut 3
