**Date:** Apr 22nd, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Graeme Rocher
+ James Kleeh
+ Iván López
+ Jason Schindler

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Worked on moving the PR to 2.5.x to 3.0.x
+ Found and fixed a memory leak with content-length exceptions
+ Trying to get the starter build passing
  + **Sergio**: I fixed that issue and merged it
  + **James**: What was that issue?  I couldn't recreate it locally
  + **Sergio**: I had to rename the Rocker template
+ Going to step away from these Netty issues for a little bit
  + **Iván**: Did you rollback the Netty update?
  + **James**: Yes I did that already
+ Need to do some migration tasks on starter
+ Going to release 2.4.3 today
+ Going to start looking at the changes required for switching to project Reactor

#### Graeme
+ This morning I was working on some bugs in the Gradle plugin and updating to Gradle 7
+ I'm trying to send a PR to Gradle 7 for user applications and to update to JDK 16
  + I don't know why we have unsupported JDKs as options on Launch.  I'm going to clean up that list
  + **James**: Those are supported JDKs right?
  + **Graeme**: They aren't LTS releases
  + **Iván**: We discussed removing non-LTS releases in the past
  + **Burt**: I think if someone needs to use a different JDK they can update that pretty easily themselves
+ I really want to get Gradle 7 and Java 16 support in for the 2.5 release
+ Worked on a PR to update the core build to JDK 16.  It is mostly updated but there are some issues with Groovy and Spock
  + Groovy 3.0.8 seems not to work with JDK 16.  I posted a message in Gitter about that
  + **James**: I sent a message to Paul about that I haven't heard back yet
+ Updated the micrometer module to Micronaut 2.4 to improve the `@Timed` support and add support for "counted" metrics
+ Andriy is continuing to work on the generics validation updates
+ Palo is working on some K8S improvements
+ Where are we at on Guide Migrations?
  + **Jason**: We are working through the last parts of generating the index in the website.
+ The "Improve this Docs" link doesn't work
  + **Iván**: I can take a look tomorrow morning
  + **Graeme**: It would be good to get those working for 2.5

#### Iván
+ Working a bit this morning with Graeme on the Gradle plugin
+ Adding new branches for the CI for the new GraalVM
  + I noticed that we still have some issues with runners not being shutdown.  I wrote some code to automatically shut them down after an hour
+ I submitted a PR to update the GraalVM version to core
  + There is an issue in the Maven Plugin where it is leaning on the version in the BOM and so the build here is failing
    + **James**: Can we change the Maven Plugin to not pull from the BOM?
    + **Iván**: Yeah if we think that is better, we can do that
    + **James**: I think so, yeah

#### Sergio
+ Worked on the Servlet project to fix the build
  + I needed to update all the tests with the SpecName and the build started passing
+ I fixed an issue in Security and released a new version of Security
+ I merged the Starter Gradle feature PR and created another PR that removes the Gradle plugin
