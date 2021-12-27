**Date:** June 1st, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov
* Thomas Wuerthinger

## Agenda

+ Current Development Activities

### Current Development Activities

### James
+ Released the first milestone of the Micronaut 3 release
+ Will get the milestone added to launch today

### Matthew
+ Working on issues encountered with errors in filters
+ *James*: Do you have a resolution for the default content type for Servlet?
  + *Matthew*: No I don't have a resolution on that yet.  I can work on that issue

### Sergio
+ Fixed a bug that I found in AWS during training last week
+ Started a review of Denis's PR
+ I found a bug that was stopping Micronaut from starting on Android
  + https://github.com/micronaut-projects/micronaut-core/issues/5516
+ Worked on a number of PRs for modules
+ Added a number of guides last week, but they aren't showing up on the site
  + *Jason*: The cache on the site needs to clear first.  That is supposed to happen once a day.  I'll look into that

### Graeme
+ Yesterday I did some looking into JBang
  + Added a PR to core to enable this support without defining a main method
  + Added M:CONFIG for configuration properties
+ Still looking into the proxying issue with CDI

### Denis
+ Working on Graal optimizations
  + *Graeme*: We are building large image sizes so he is working on getting smaller image sizes and also looking to improve startup time

### Burt
+ Started working on some guides for Oracle functions
+ Will also be doing a guide for Kafka streaming

### Iván
+ Have been working on the Gradle plugin
  + I'm taking a look at builds with Kotlin as they aren't working with GraalVM and OpenAPI
+ Will be moving to the Maven plugin soon to do the same
+ I reviewed some guides
