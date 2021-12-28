**Date:** November 2nd, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Denis
+ I completed some updates regarding eliminating some properties in the creation of bean definitions
  + https://github.com/micronaut-projects/micronaut-core/pull/6459
  + I'd like to see if we can eliminate these by introducing a new internal annotation
  + *James*: I think if you have to do remove these for the test to pass that is probably a breaking change
  + *Denis*: I agree
  + *Discussion around options for enabling this behavior in a way that doesn't introduce a breaking change*
+ I also fixed some bugs in Micronaut Data and did a release

#### Burt
+ Thank you for the PR reviews.  I was holding off on the documentation until I made sure that I was approaching it right
+ *James*: On the X509 update, I noticed that you are using a configurable regex to pull out the username
  + *Burt*: I'll document that, that is the same regex that Spring uses for this purpose
+ I'll be taking a look at the grpc jwt thing next

#### Jonas
+ I have a PR for a JsonView annotation
  + https://github.com/micronaut-projects/micronaut-core/pull/6460

#### Cédric
+ I've been working on documentation for the Gradle plugin

#### Iván
+ I've been working on the Maven plugin
  + I submitted a PR that Graeme approved this morning
  + I'm working on an issue that a user is having with docker and JDK 17
+ Added a PR to Core : https://github.com/micronaut-projects/micronaut-core/pull/6465
+ After these Maven tasks, I want to get back to OpenAPI to fix a few issues before the next release
+ *Discussion around choosing and setting a specific GraalVM version in the Gradle plugin*

#### Sergio
+ I have been working on security with jwt caching
+ I reviewed the x509 update and the guide from Burt
+ I also reviewed the Gradle documentation
  + *Conversation around how we are currently generating documentation and how it can be improved*

#### James
+ I've been working on various 3.1 tasks
+ We're preparing to release 3.2 on Nov 15
