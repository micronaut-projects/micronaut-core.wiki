**Date:** September 16th, 2021

## Attendees

+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Jason Schindler

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Spent some time with KSP
  + I'm trying to figure out how to get generics for a class
+ Graeme reported some issues related to Groovy that I'll be looking at today or tomorrow

#### Sergio
+ Have been looking at an issue raised in Micronaut Lambda
  + https://github.com/micronaut-projects/micronaut-aws/issues/1077
    + More details in this discussion: https://github.com/micronaut-projects/micronaut-aws/discussions/1177

#### Iván
+ Worked with Cédric yesterday on some issues with Gradle
  + https://github.com/gradle/gradle/issues/18290
  + https://github.com/micronaut-projects/micronaut-gradle-plugin/pull/228
+ Updated flyway to a new version and it seems to be working
+ This morning all of our JPA applications failed in our GraalVM tests
  + There have been some changes that they pushed are a breaking change
  + GraalVM has stated that they are going to put the original methods back so that this isn't done as a breaking change
  + Hopefully there will be a PR today or tomorrow and all of our tests will start passing again
