**Date:** October 14th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Sergio
+ I have published the MongoDB guides
+ I have updated client credentials and Auth0 guides

#### Iván
+ I've been working on OpenAPI and have started doing some analysis on a commit that someone submitted
  + I noticed that we didn't have support for Java Records so I fixed that
+ I submitted a PR to update to the latest Netty
  + As part of this I updated the project to use the Netty BOM
+ I also tried using the latest RC Kotlin with JDK 17 and it worked, so when that is released we should be able to update everything in starter

#### Burt
+ I'm going to start working on the X509 security stuff

#### Graeme
+ I've been working on the buildtime JSON serialization and deserialization stuff
  + I'm starting to refactor the initial work that Jonas did to use more build-time knowledge and less runtime knowledge
+ Oracle has submitted a project proposal to Eclipse Foundation for a project that is named OpenDI as a CDI-Lite implementation with Micronaut

#### Denis
+ I'm working on Micronaut Data Criteria API
+ Also working on CDI-Lite

#### James
+ I took over the static resource work in servlet so Matthew could work on the AWS filters
+ I spent some time working with KSP and learning how to debug the compiler
  + Currently I'm having issues determining if a value from an annotation is a default or not
