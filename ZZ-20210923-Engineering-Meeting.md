**Date:** September 23rd, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Working on https://github.com/micronaut-projects/micronaut-core/issues/6195
+ Reviewed a bunch of PRs
+ I'd like to do a 3.0.2 release this week
+ I'd like to look at some of these Groovy issues today as well

#### Jonas
+ I found an issue in the jackson PR with a Graal test case and I'm trying to debug that
  + https://github.com/micronaut-projects/micronaut-core/issues/6205

#### Graeme
+ I sent a PR for the repeatable qualifier stuff
+ Also working with Cédric and Denis to help coordinate performance optimization work
  + We will introduce some opt-in switches in the Maven and Gradle plugins to maintain backwards compatibility

#### Denis
+ I've been working on some Data issues and rewriting some of the documentation there
+ I was working on some debugging around tracing and context propagation
  + I fixed one use case where Reactor was executing an extra step on POST or PUT requests with a body

#### Palo
+ I have finished loading the configuration from mounted config maps in the K8S module
