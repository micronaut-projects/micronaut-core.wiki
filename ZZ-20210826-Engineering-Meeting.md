**Date:** August 26th, 2021

## Attendees

+ Burt Beckwith
+ Andriy Dmytruk
+ James Kleeh
+ Jonas Konrad
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Worked on bean introspections and abstract classes
  + I found that Groovy was behaving differently than Java in regards to classpath introspections
  + There isn't a great way to test this because the bean introspections don't expose a way to specify a classloader
  + I worked on adding the ability to specify a classloader and that all seems to be working
    + For Java it was relatively easy, but for Groovy it was more complicated
+ Also started looking at: https://github.com/micronaut-projects/micronaut-core/issues/6062
+ Will probably do a couple of releases of 2.5 and 3.0 with minor updates tomorrow or today

#### Burt
+ Picked up the native image updates for the Oracle Cloud guides
  + This required a few pull requests to the Gradle and Maven plugins as well as starter to change how native images are built for Oracle Cloud

#### Denis
+ Continuing with the specs
+ Doing some experimentation with GraalVM improvements
+ There was a PR for the data project that is failing in CI due to some error in the tests between Java 15 and 16

#### Andriy
+ I'm finishing the OpenAPI server generator and writing some tests to validate it

#### Jonas
+ I finished going through all the tests on my JSON seralizer/deserializer except for Kotlin but that will need to be supported separately.
  + **Team discussed Kotlin-specific serialization options**
  + Found in the Groovy implementation that there are cases where the Java code that is generated is incorrect
