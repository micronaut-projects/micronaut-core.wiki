**Date:** Jan 12th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ Dean Wette

## Agenda

+ Current Development Activities
+ Open Discussion

### Current Development Activities

#### Graeme
+ Fixed some bugs yesterday
+ Presented at the Java Champions conference
+ Sent a PR for copy constructors in bean introspections for James to review
  + To support Micronaut Data when have Java records or data classes and you want to mutate the id by returning a copy of the object along with some other use cases
+ Currently reviewing a Micronaut Data PR for persistence events
  + PR currently makes each entity a bean because there is no way to define executable methods on introspections right now
  + Was planning on adding that in the near future so decided to work on it now
+ Spending time on CDI as well
  + There are some things that are potentially breaking with CDI that we should discuss
+ Have been meeting with the CDI working group on CDI Lite
  + These meetings are occuring on a weekly basis
  + Goal is to have a working POC from Quarkus and Micronaut by the end of the year
  + Do not think that we will have a complete spec by the end of the year

#### James
+ Working with RxJava
  + Someone reported in Gitter that there are situations where both our client and server will attempt to release the buffer
  + Things like `switchMap` and `flatMap` in RxJava can actually buffer results, so `onNext` can happen after the data is released
  + Updated our client to use `Single` where it makes sense and now I think I'm encountering an RxJava bug

#### Iván
+ Finished the banner and submitted a PR
  + If anyone has comments, let me know, otherwise we will add it in 2.3
+ Had a call with GraalVM team member yesterday to learn more about how to debug in GraalVM
  + Discovered an issue with Gradle Cache
  + Submitted a PR to fix and Graeme merged it yesterday
+ Thymeleaf integration failed with GraalVM
  + Reported the issue this morning
+ Submitted a PR to update Micronaut to the latest Netty and that has been merged
+ Have started updating the GraalVM test applications to use the Micronaut Gradle plugin

#### Sergio
+ Will be picking up some pending things in security and AWS
+ The guides updates haven't progressed recently
  + **Iván**: Would you like some help with that?
  + **Sergio**: Sure, if you have time
  + **Iván**: Let's catch up tomorrow morning

#### Burt
+ Pushed some more commits to JMS for documentation
+ Original PR author will be reviewing my work and said they would get back to me by the end of the week
+ Still making progress on JMS and hoping to have something releasable around Monday

#### Dean
+ Found a few other issues with the test containers work and discussed with James
+ Talked with James about changing configuration features for test containers to not be hardcoded

#### Pavol
+ Finished the upgrade of the discovery module in Micronaut Kubernetes
+ Yesterday started preparing a guide that combines Micronaut with OCI (Oracle Cloud) functions and SQL
  + This might be very large.  It might be too large for the guide
+ Found that MySQL test containers aren't working with @MicronautTest due to the order of execution of the extensions
  + **Iván**: What you can do is annotate the test with MicronautTest and then use the special TC URL with it

#### Álvaro
+ Have been able to put the Maven and Gradle plugins in the same build
  + Had to use the Maven tooling for pretty much everything in order to make this work which eliminates Gradle for most of the things
  + Had to customize Gradle generation and then use a Gradle plugin that invokes Maven under the covers
  + This leaves Gradle just for the dependencies
  + Chatted with Grame about this and agreed that we should share the same docker code.
   + We should use a shared docker service that is independent of both the Gradle and Maven plugins and both use that
    + Doing this will introduce breaking changes to the Gradle plugin, so for the time being I would like to pause the joint plugin until a later release
+ Planning to publish a minor Micronaut Kubernetes release before 2.3 with work from Pavol
+ Also planning on publishing an update to Micronaut Cache to fix some issues and address some old PRs
