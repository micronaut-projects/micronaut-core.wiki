**Date:** August 24th, 2021

## Attendees

+ Burt Beckwith
+ Cédric Champeau
+ Andriy Dmytruk
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Matthew Moss
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Looking into issues in core
+ I'm going to start investigating ksp this week for the native Kotlin compiler

#### Jonas
+ I've been working on bugfixes and discovered some limitations that my parser still has
  + One of which is with "update value" which we use during property binding
  + Also have not implemented JSON views
  + I can't run the tests for inject-groovy and inject-java because the generator needs to be an annotation processor and it depends on inject-java

#### Andriy
+ I've been continuing with OpenAPI server generator and I think I'm pretty close to finishing it
+ I'm also looking at doing a guide for the OpenAPI generator

#### Cédric
+ I've been working on the micronaut-gradle plugin but I'm waiting on some updates to be merged into the GraalVM plugin
  + Many of the issues in the plugin will be closed when we move to the official GraalVM plugin
+ Will be looking at the Micronaut Gradle plugins at some point and will be reaching out for some information regarding how that is set up

#### Matthew
+ Worked on servlet last week and did a PR but I need to fix some of the checks

#### Burt
+ I have been working on guide stuff
  + I started going through the security guides and ran into issues with some of the reactor stuff
  + I've sent a number of PRs to fix these

#### Denis
+ I'm continuing with the CDI tests
  + I found a few things that don't seem to be working with the type visitor that I'm looking at
  + We have a custom proxy cache and it doesn't work correctly when there is a factory with a method
    + I'm not sure this is supposed to work, but I think we should disable the proxy cache if the bean has annotations.  I'll talk to Graeme about this

#### Palo
+ I have started working on the K8S informer pattern and have it basically working
  + I'll be sending an additional PR that builds on this further
