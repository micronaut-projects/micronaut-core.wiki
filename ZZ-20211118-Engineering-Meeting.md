**Date:** November 18th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler

## Agenda

+ Current Development Activities
+ Demo of AOT Work

### Current Development Activities

#### James
+ With the release of Kotlin 1.6 and some updates from KSP, I've been continuing working on our KSP implementation
  + I almost have it but there are some things that I've had to work around
  + I'm making good progress here

#### Cédric
+ I've worked on a Gradle bug with the GraalVM plugin which should be released next week
+ I'll be doing a demo of the AOT stuff today as well

#### Iván
+ I finished the Kotlin 1.6 upgrades in core and starter
  + This also includes the update to JDK 17
+ I think after we release 3.2 we should update our modules to use Kotlin 1.6 and JDK 17
+ I'm continuing to work on the access style annotation
  + I won't be able to finish this for 3.2 but it will be ready for 3.3

#### Sergio
+ I wrote a guide about Java Records with Micronaut Data and I want to have it live on Monday for the next podcast
  + I will ask Iván for a review of this

#### Jonas
+ I worked on some fairly minor bugs
+ I started working on the TOML support thing
  + https://github.com/micronaut-projects/micronaut-toml
  + Everything seems to pass and be working
  + I haven't started the updates to starter yet in order to generate TOML configs

#### Graeme
+ I'm still working on the serialization stuff.  That is coming along but I think I need about another week for documentation and tests
+ The OpenDI stuff is now in a public repo as a part of the Eclipse EE4J
  + https://github.com/eclipse-ee4j/odi
  + It went past all of the legal review
  + The actual status of the project is there isn't much code because most of the code is in micronaut core
  + There is still work to be done to get the TCK passing

#### Palo
+ I started integrating the official SDK operator support and I hope to have something working maybe next week
+ Also while I was researching around this operator stuff I noticed that many things using Kubernetes are built on fabricator

#### Matthew
+ I will be looking at jetty/undertow servlet issues today/tomorrow

### Demo of AOT
* **Cédric demonstrated AOT optimizations that he has been working on to the team**
* **Team discussed potential optimization paths and enhancements for future versions of Micronaut**
