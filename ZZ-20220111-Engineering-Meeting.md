**Date:** January 11th, 2022

## Attendees

+ Burt Beckwith
+ Andriy Dmytruk
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ John Shingler
+ Denis Stepanov
+ Tim Yates

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ I've been looking at an issue from Denis on annotation default values
  + I think the solution I put forward would work in normal cases but since we do compilation in running tests I need to try something else
+ I've also brought in the latest changes to 3.2.x

#### Jonas
+ I did more HTTP stuff and fixed a number of my previous PRs
+ I also updated this PR: https://github.com/micronaut-projects/micronaut-core/pull/6657

#### Tim
+ I have made a start on the proxy host header issue
+ I've made my last changes to the security endpoint that I have been working on

#### Burt
+ I pushed the X509 stuff and it should be ready to go but I'm getting a new test failure in CLI
  + I will update the guide
+ I am planning on doing a tracing release in the next week or two before 3.3
+ I will be reworking some of the guides to have a core guide for things like data and then follow-up guides that are more specific

#### Matthew
+ I finished up the PR for the body spec
  + The part I was debugging was annotations for type arguments on generics was broken from Java 8 and fixed for Java 9

#### Iván
+ I have been writing docs about how the GraalVM CLI stuff works
+ I have been working on OpenAPI
  + I opened a PR that is failing because it depends on 3.3.0
+ I have been working on an issue that a user reported with a Jackson module that fails with GraalVM
  + I found a fix that is only working locally but when you build it on Docker it fails
  + Even if you use Java 11 to build the native image, it is using Java 17
  + I think this is an issue with the GraalVM image, but I'm not sure
+ I've also been updating Liquibase to the latest version and will do the same with Flyway

#### John
+ I'm working with Burt on the guide changes

#### Denis
+ I created the MongoDB PR
+ Thank you James for looking at my issue with core
+ I was looking into ways to add more configuration options for logging
  + https://github.com/micronaut-projects/micronaut-core/pull/6737

#### Graeme
+ I'm working on the serialization stuff
+ The CDI acceptor stuff is working better and is ready for review
+ I will also be more involved in some of the guide development soon

#### Palo
+ Today I'm finishing the documentation for the operator and will be splitting my PR into smaller PRs that are easier to review

#### Andriy
+ Working on the OpenAPI server stub

### Adding Java Module Support to Core
+ *James*: During the 2GM town hall someone asked about the Java Module stuff in Micronaut Core
+ *James*: I suggested that we wait until Micronaut 4 to start work on this as we will not be able to do this with Java 8
+ *James*: Is anyone opposed to us creating a 4.x branch for this person to start working on this?
+ *Jonas*: Why do we need to wait for Java 11?
+ *James*: There is extra stuff that you have to do for Java 8 and I would prefer not to add that just to remove it later
+ *Team agreed to the creation of the 4.0.x branch early*
