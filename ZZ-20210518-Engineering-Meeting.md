**Date:** May 18th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Sergio
+ Since thursday, I have been working on AWS (Lambda, Secrets Manager, Parameter store support mosty) and Security module (I have started Micronaut security 3.0.x branch)
+ I have written drafts for hazelcast guide, hashicorp guide and secrets manager as well

#### Matthew
+ Finished up test fixes for principal binding with tomcat and undertow
+ Switched out Netty for Jetty/Undertow in Micronaut Security and found some failing tests.  Going to take a look at that today

#### Iván
+ Discovered an issue with GraalVM and Flyway
+ Yesterday tried the latest Netty version that James merged with GraalVM because we moved from 59 to 64
  + There were a couple of issues and I fixed them
+ This morning I started with Liquibase but moved to other modules because GitHub Actions is stuck
+ Will continue to move modules to 2.5 to make sure they work because once we start moving to 3.0
+ **James**: I noticed that a new version of Spock was released
  + **Iván**: I noticed that too and tried to do some updates and everything worked
  + **James**: Can you send a PR to the template?
  + **Iván**: I can do that, but the PR updates the gradle.properties and that file isn't copied to other repositories
  + **Iván**: I think this weekend we will get auto PRs for that update
  + **Denis**: Spock supports parallel running tests but I don't think we support it
  + **Iván**: I saw that in the release notes.  I can take a look at that.  If that will work it will improve our speed quite a bit
  + **James**: I also think we should update Micronaut Test
  + **Graeme**: When we do that it will automatically update the BOM too

#### Graeme
+ Been working on the CDI stuff.
  + Sent a lot of PRs but the actions aren't running at the moment
  + **Graeme walked through the PRs with the team**
+ Working my way through the CDI Spec and broke my work into 3 sections
  + Core
  + Model
  + Runtime Extensions
+ There are some things that I am adding to the CDI module that we may want to consider adding into core
+ **James**: I was thinking about the change to Reactor and the modules, and I think what we should do is branch the modules and switch them to reactor independently so they can be released like that, and then in Micronaut 3 we can use the migrated version
  + **Sergio**: Most of our modules use RxJava now
  + **Graeme**: I also want to make sure when we do this switch that Denis has a chance to check the performance of it
  + **Sergio**: What will we tell the users of the applications?
  + **James**: We'll say you can add a dependency to RxJava2 and carry on your business, or you can switch to project Reactor
  + **James**: It will be the same thing with Javax
  + **Denis**: Would it help to make the dependency in the implementation scope?
  + **James**: Is the benefit of that if they don't want to use reactor that they don't see the classes?
  + **Graeme**: Yes
  + **James**: I think we should encourage users to switch to Reactor
  + **James**: We don't need to make a decision on this today.  Everyone please think about it so we can discuss it next time
+ We currently support open tracing but open tracing has been deprecated in support of open telemetry.  The plan is to split the tracing module into open telemetry and open tracing

#### Denis
+ Looking at some data issues
+ Released a new version of Data

#### Palo
+ Have been working on a Micronaut showcase for Oracle cloud that illustrates the use of Micronaut with a number of technologies and instructions on deployment
  + Intend on also illustrating this deployment on AWS
+ I have some other issues and improvements to work on for Micronaut Kubernetes on Micronaut 3
