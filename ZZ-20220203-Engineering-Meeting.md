**Date:** February 3rd, 2022

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ Andriy Dmytruk
+ James Kleeh
+ Jonas Konrad
+ Álvaro Sánchez-Mariscal
+ Matthew Moss
+ Jason Schindler
+ John Shingler
+ Tim Yates

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ I'm planning on doing a 3.3.1 release today
+ I started getting configuration properties stuff going with KSP
  + As I'm going through the KSP stuff, I'm almost entirely relying on the class element API

#### Andriy
+ I've done the guide for OpenAPI Server and next I will do one for client generation

#### Tim
+ I did the BOM to RxJava and Reactor projects and did releases for those
  + Next I will get the BOMs into Micronaut Core
+ I will be looking at Flyway next

#### Jonas
+ Yesterday I worked on de-serialization for resource classes
+ Since then I've been looking at fuzzing for the HTTP module

#### Sergio
+ I've been doing some PR reviews
+ I'm looking at the Azure module right now
+ We have Azure Http Test that has a dependency on Jetty
  + Since this is something that will only be on your classpath, can we do a major upgrade of the Jetty upgrade without waiting for Micronaut 4?
  + It would be good if we could just update this to 11 once we verify that it works
  + *Team discussed implications of this upgrade*

#### John
+ I've been doing updates to guides

#### Matthew
+ I'm looking at a core issue regarding how annotations are being applied to a container
+ I have some other PRs that I need to get reviewed

#### Álvaro
+ I'm working on implementing Micronaut AOT on the Maven plugin as well as the latest GraalVM native image

