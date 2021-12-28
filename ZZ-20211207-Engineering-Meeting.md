**Date:** December 7th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ James Kleeh
+ Jonas Konrad
+ Matthew Moss
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Working on generics with KSP

#### Jonas
+ I did the packlining thing that we discussed last week
  + There was another issue with git requests
+ I've finished the low-hanging fruit for the JSON mapper module changes
+ I also worked on a bug reported at Oracle
  + It turns out with Micronaut 3.2 if you have a small Xmx with native image it leads to a lot of out of memory conditions
  + *Team discussed options and repercussions of not doing Netty static initialization at build time*

#### Sergio
+ I worked on the CI configuration for the email module
+ We have someone that submitted a PR to the views modules for GTE that I will review

#### Denis
+ I've been working on PR reviews and improvements for the Kafka module and have released a new major version of that module
+ I fixed a few issues in Micronaut Data and released a new version of that today
+ I'm also working on the Mongo stuff

#### Cédric
+ If you upgrade any project to the latest build stuff, you will see that we have the Flaky-test dashboard with Gradle Enterprise
+ I'm going to release a new version of the Gradle plugin

#### Matthew
+ I've been doing some triaging of core issues especially old issues
+ I discovered an issue with Kapt importing a non-existing class in some situations that I'm investigating now
