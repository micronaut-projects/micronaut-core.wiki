**Date:** January 27th, 2022

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ Andriy Dmytruk
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ John Shingler
+ Denis Stepanov
+ Tim Yates

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Worked on the 3.3 release yesterday which didn't happen because of some issues with the starter build
  + The goal is to get it out today
+ I'll spend some time this morning reviewing the PRs that Graeme messaged me about
  + I don't know if this community one will make it in or not because it is a larger change

#### Sergio
+ I added a feature to starter for AOT and the email implementations
+ I think we probably have some things broken for the Gradle Kotlin DSL because we aren't doing a lot of testing
+ I added some PRs to add some Gradle features to the build like Gradle Enterprise and Gradle cache
  + I set them as not visible for the time being

#### John
+ I pushed a PR for one of the guides and started the next one

#### Iván
+ I upgraded core to GraalVM 22.0
  + This morning I noticed there was a new version of 22.0.2 which I've updated
+ I recorded a video to show how to add a new GraalVM release to the build pipeline
+ Yesterday I had a call with Álvaro explaining the guides so I spent some time today writing some more documentation in the guides repo

#### Jonas
+ I spent yesterday working on a CORS problem that turned out to not be an issue
+ I Also noticed that Let's Encrypt is expiring some certificates to be revoked tomorrow
  + I don't know how the acme module works, but we should provide some instructions on how to get new certs
  + It might be as easy as deleting the existing certificates and restarting the service
+ I worked on refactoring the http pipeline setup today

#### Tim
+ Yesterday I was working on stopping startup when a config uses unknown properties from enums
+ I've been looking into the starter app looking at Sergio's PRs

#### Graeme
+ I've been helping with some tracing updates with Denis
+ I've been playing with Micronaut Data and MongoDB
+ Something I think we should improve a bit is how we manage test resource lifecycles in Micronaut Test
  + *Team discussed options for starting testcontainers and other resources across entire suites for all supported test frameworks*

#### Cédric
+ I have created a PR in the Gradle Plugin to modularize the project into several plugins
  + I'm waiting for feedback from the Gradle team to see if there will be issues when we release a new version
+ I started work with integrating Micronaut AOT with Oracle Functions

#### Denis
+ I managed to release the MongoDB work last week
+ I also tried to migrate Micronaut Data Gradle build to use the Gradle catalog and that brought up some un-related bugs that I fixed
+ Today I fixed a problem with tracing publisher that didn't implement core publisher from reactor
  + That might cause some problems because if there are custom publishers that don't implement core publisher the context will be lost on them
  + *James*: I would personally like to deprecate custom publishers
+ I wrote a blog post draft for the MongoDB release

#### Andriy
+ The OpenAPI service generator stuff was merged
+ I started working on a guide
+ *James*: I think it would be interesting to see how we can integrate that into our CLI

#### Matthew
+ Continuing on bugfixes in core

#### Álvaro
+ Working on the Maven Plugin
  + I've been taking a look at the build because it was failing
  + I'm having problems running it locally and some of the tests are crashing due to the native image generation

### Configuration property checking
+ *Team discussed options for validating that configuration keys are not misspelled or missing*
