**Date:** November 23rd, 2021

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Iván
+ Spent some time yesterday reviewing a few guides that Sergio created
+ Also spent some time with the Java Records guide with GraalVM
+ I worked on the accessor style annotation
  + I would like to have a call with James later to discuss a few things

#### Denis
+ I created a few PRs for Micronaut Data to prepare for the next release
+ I'm also working on the Mongo stuff
  + I'd like to pull in some of the serialization updates for this
+ *Team discussed the Criteria API and expandable parameters with build-time optimizations*

#### James
+ I spent a majority of the day getting everything merged up into 3.2.x
  + I had to do some updates of RxJava3
+ I released an update to Micrometer which includes metrics for gRPC
  + It also included a bugfix that was impacting people using metrics with a reactive context configuration
+ The goal is to do the 3.2 release today

#### Cédric
+ I've been meeting with the Gradle guys on a few issues
  + I shared some problems that we are having with our composite build system
  + They are using Micronaut as a real world example on improving this experience in the coming year
+ I have a GraalVM plugin update that we need to release
+ I have also done a release of the gradle plugin.  Thank you for fixing the docs

#### Sergio
+ I've incorporated your changes James and did a release of Micronaut Security
  + This includes a new feature that allows some auto configuration for Keycloak
+ I wrote a draft blog post of new features in the modules
+ I would like to add a module called micronaut-email that will support different providers for sending emails from Micronaut
  + *James*: Have you thought about including view rendering for templates?
  + *Sergio*: Yes.  I think we are going to find that the views module is tightly coupled with HTTP, but we should include this

#### Jonas
+ Last week I worked on the starter code to add support for TOML
  + *Team discussed options for generating config for TOML when maps are "nested"*
+ I am looking at some performance around Micronaut hosting static files due to an issue that someone brought up at Oracle
+ I am also looking at an issue where Micronaut does not do SSL verification if a trust store is not configured
  + https://github.com/micronaut-projects/micronaut-core/issues/4116
  + *Team discussed security implications of this bug and agreed that it needs to be given priority for 3.2*
