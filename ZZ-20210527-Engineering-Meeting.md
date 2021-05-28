**Date:** May 27th, 2021

## Attendees

+ Burt Beckwith
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Finished the Jakarta inject conversion
+ Released 3.0.0-M1 of core
+ Found issues in starter using the milestone. Will likely release starter with the failing tests instead of releasing M2
+ Working on a document to present to the TAB about the API surface of Micronaut and third party dependencies

#### Iván
+ Finished GraphQL guide
+ Added GraphQL app to GraalVM CI
+ Attended GraalVM meeting
+ Module maintenance on Gradle plugin
+ Moving resource calculation into Gradle plugin

#### Graeme
+ Looking into proxy generation improvements
+ Going to add support for @Inherited
+ Fixing issue in Micronaut Test with static before all method injection

#### Denis
+ Continuing document datastore support
+ Discussed GraalVM no longer making bug fixes for Java 8. Will change our CI to no longer test Java 8 for GraalVM

#### Burt
+ Discussed reading the request body in a filter. Group provided options including constraints and AOP

#### Matthew
+ Continuing running security tests and fixing issues with our servlet support
+ Discussed default content type Netty vs Servlet. Will change it for 3.0. Currently servlets default to text/plain while netty defaults to json (correct)
+ Should finish the servlet work soon and will switch to core bugs
