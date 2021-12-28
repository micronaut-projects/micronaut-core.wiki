**Date:** September 8th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Worked on an issue regarding having Void as the type argument for a method on a declarative client
+ User reported an issue with the input stream support and I discussed it with Graeme yesterday
+ Other miscellaneous bug fixes
+ The 1.0 release of KSP was done yesterday, so the API is no longer in a flux state

#### Matthew
+ Started work on Micronaut Servlet static resource hosting for Tomcat and Undertow

#### Sergio
+ I spent some time today creating a PR with a bug regarding the project reactor context not being present in some situations
+ I submitted a PR for environment deduction within tests that is probably a breaking change
  + https://github.com/micronaut-projects/micronaut-core/pull/6127
  + *Team discussed use cases for environment deduction*

#### Iván
+ Yesteday I was trying to reproduce an issue with GraalVM and the Scheduled annotation that only happens on JDK 17 on the CI
  + I am not able to reproduce it locally
  + I can try to download the generated executable on CI and try to run it locally
+ I fixed a bug in OpenAPI and released a new version
+ A few things were broken on CI after Cedric's changes were merged yesterday
  + Cédric fixed one of them
+ I'm cleaning up the CI a little bit and working on some applications that had stopped working like elasticsearch

#### Graeme
+ Working on a change where you'll be able to use a refresh event that will reload any HTTPS certificates without restarting the server
  + *James*: micronaut-acme does something like this.  We should make sure that it is compatible with your change
  + *Graeme*: It should be compatible but I'll have a look at that
+ Next I will look at exposing different ports with different HTTPS configurations
+ *Team discussed methods for performing log aggregation across services and across reactor threads*

#### Palo
+ Working on Kubernetes. New work is done and am now working through tests
+ Working on rebuilding Micronaut within the Oracle environment

#### Burt
+ Working on adding Native Image support to the Oracle guides that I created
