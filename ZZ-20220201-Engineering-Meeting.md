**Date:** February 1st, 2022

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ Andriy Dmytruk
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ John Shingler
+ Denis Stepanov
+ Tim Yates

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ I've been working on KSP integration which is great
  + Having some difficulties mapping their API to our use cases but making progress

#### Andriy
+ I'm finishing writing the OpenAPI Server Guide
  + We can't publish immediately because we are waiting for a release

#### Tim
+ I've been working in the security module with hateoas
+ I've also been working the starter module with Sergio

#### Sergio
+ I've been reviewing PRs

#### John
+ I've finished getting the guides to build on Windows and will be doing a PR soon

#### Jonas
+ I'm working on HTTP2 multi-plexing with channels
  + It seems to be working but there might be downstream issues because there were places that we were relying on the channels
+ I finished the starter support for toml
  + *Team discussed how to test starter changes*
+ I also fixed the issue that Graeme promoted yesterday about validation failures causing nullable parameters to be set to null

#### Palo
+ I'm working on the Azure Module
  + I have added the new build plugins
  + I've updated it to ease the creation of credentials

#### Denis
+ I implemented a few things for the Mongo support
  + Reactive driver for mongo
  + Specifying the base name in the repository annotation
  + Some performance improvements
+ I've started to look at some performance improvements for the serialization module

#### Cédric
+ I have released a new version of the Gradle plugin with a couple of bug fixes including building native images in docker and building Oracle functions
+ I have submitted a PR on Matt Raible's repository to upgrade to latest Micronaut and include AOT
+ I'm working on integrating the GraalVM configuration repository into the build tools and working with that group

#### Álvaro
+ I have been able to fix the Maven plugin build
+ I am working on some updates for the Maven plugin
+ Once I'm done with this I will start looking at guides
