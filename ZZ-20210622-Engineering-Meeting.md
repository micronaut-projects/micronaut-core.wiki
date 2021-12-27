**Date:** June 22nd, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ Pavol Gressa
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler

## Agenda

+ Current Development Activities

### Current Development Activities

== 20210622

#### Iván
+ Have been working on the Micronaut 3 upgrade in the different modules
  + Cache module
  + Flyway
  + MQTT
+ An issue was found with the guides that I worked on.  Some guides are failing on CI with JDK 8
+ I updated the PR for the maven plugin to add a flag to disable the generation of the resource file

#### Graeme
+ Looked at some of the items that Ivan was working on with the modules
  + It would be good if we implemented a type element visitor in a project called upgrade-helper that provides upgrade guidance
  + *Iván*: That won't work out of the box because once you update your project to 3.0 it won't compile
  + *Sergio*: Many people will try to upgrade by changing the version in their properties.  Even with this we need a lot of documentation to help people out
  + *Graeme*: Absolutely
+ Working on changing on how we deal with annotation metadata so that we respect @Inherited correctly
  + Right now if you have @Requires on a parent class and you subclass it, it will automatically inherit all those requirements
+ Adding tests for the behavior with regards to inheriting qualifiers and inheriting scopes.
  + In Micronaut 2 if you subclass another bean, it will automatically inherit the qualifiers from the parent bean, which is undesirable.
+ I think it is hugely optimistic that we are going to get the release out by the end of July

#### Denis
+ I'm looking at how native image is done as we have found some issues with Graal

#### Burt
+ The FN framework is really strict about classloader isolation and that created some complications with my testing.  I've worked past that and managed to get the PRs that were waiting on clean builds all merged.
+ Going to provide some documentation around mocks

#### Cédric
+ Still waiting on approval on the PR for the Micronaut GraalVM Maven Plugin
  + Iván: I cannot approve the PR because I created it, but I can merge it

#### Sergio
+ I updated Micronaut Security to Micronaut 3
+ I found some regressions in Micronaut 2.5.6 that have been fixed on 2.5.x in core, so I think they will be released in 2.5.7
+ Micronaut Security has a bunch of Geb tests.  I have updated them to use the TestContainers
+ Released Micronaut Security 2.4.3 with some changes from Palo
+ Working on the move to Reactor
  + *Graeme*: What is the ETA on the Reactor stuff?
  + *Sergio*: I'm out next week so I would like to at least have the PR submitted by the end of this week
  + *Sergio*: There are some instrumentation classes and I'm not sure how we will handle that
  + *Graeme*: Reactor has a context concept where you can store variables including things like the HTTPRequest so we can use that instead of Thread local
  + *Graeme*: This is a larger piece of work

#### Matthew
+ Looking at a bug in a branch off of 2.5 that James had set up where it was causing a compiling crash when you annotated a bean with Introduction and Around advice on a Groovy class.  After this I'll be looking for more work
  + *Sergio*: There are a lot of modules to convert to 3
