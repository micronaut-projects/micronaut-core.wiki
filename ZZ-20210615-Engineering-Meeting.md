**Date:** June 15th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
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

#### James
+ Working towards getting Micronaut 3 M2 released
+ Starter was broken with Micronaut Test due to the change to Jakarta
+ Also planning on doing a 2.5.6 release today as well
+ Worked with Denis on the filters yesterday and found some ways to improve the way those work
+ I'm going to merge my PR and then revisit the performance of it later
  + *James*: If Denis can do a PR that maintains the new behavior and updates the performance
  + *Denis*: I can do that but I don't want to be the person that goes behind others and improves performance
  + *Graeme*: We need to create and lean on performance benchmark testing so that we can measure if changes have a good or bad impact on performance
  + *Graeme*: There are decisions that Micronaut made that impacts performance
    + Micronaut includes an HTTP client on the classpath by default
    + Micronaut parses YAML config by default and Quarkus uses property files
    + Micronaut includes validation on the classpath by default
  + *Denis*: I have a benchmark project that I am using for my own measurements
  + *Sergio*: It would be good if you could share that project with the rest of us so we can chime in

#### Iván
+ Working on the RabbitMQ module as it was failing on Micronaut 3
  + I'd like to discuss the removal of the deprecated @Body and @Header annotations
  + *James*: I think it is a chicken and egg issue where the new implementations map to the old ones
  + *Graeme*: Can we do a meta-annotation approach like we did with javax?
  + *James*: We could do that, but I don't know if that is a great experience if someone wants to write another implementation of messaging with something else
  + *James*: Would it be better to just make the cut and release a version of RabbitMQ that depends on Micronaut 3 M3?
  + *Graeme*: The issue with that is that the Maven and Gradle metadata would have a reference to the M3 release
  + *James*: Once Micronaut 3 is released, we could do a patch release of those modules to reference Micronaut 3 directly
  + *Graeme*: How many people are building messaging modules?
  + *James*: We've had one or two community attempts at it already
  + *Graeme*: At the end of the day, you'll probably be doing the release so I'll leave it up to you
  + *James*: I'm leaning towards doing a release with a dependency on a milestone release
+ I also fixed the bug where @Introspected classes aren't being auto-added to GraalVM
+ I also removed Java 8 to the Graal pipeline and added Java 16

#### Graeme
+ Introduced Cédric to the team
+ I have been working on the CDI stuff
+ They have modified the TCK on the CDI spec to support Micronaut
+ There have been a lot of refactoring discussions with Oracle and RedHat people on the TCK
  + For example, in Micronaut some errors will be compilation errors instead of an error at deployment like what would happen with JBoss
+ I'm almost there with most of the stuff for core
+ And I saw the issue that James had about inheriting annotation metadata and I need to handle that
+ One thing I wanted to discuss is that we are probably going to need to do 2.0 releases of the Gradle and Maven plugins for Micronaut 3 with updated DSL.  That is going to be Cédric's primary focus
+ When is the plan to release Micronaut 3?
  + *James*: The current target is the end of July
  + *Graeme*: I think that might be unrealistic for getting these updated in time.  I was thinking it might make more sense in August or September
  + *James*: I think we should try to target the end of July
  + *Graeme*: I'll leave that to Cédric to see if he thinks there is enough time there
+ Another item is that the Gradle plugin for GraalVM might be changing quite a bit soon and that might conflict with an end of July release
  + *James*: I don't think we should stop ourselves from changing starter to use a newer version of a Gradle plugin
  + *Ivan*: We did that with Micronaut 2.  We added the Gradle plugin in 2.1
  + *Graeme*: There might be some duplicate work then for a bit to support both plugins
  + *James*: I don't think we have a responsibility to maintain the new plugin.  If people
  + *Cédric*: I only have 4 weeks as I'll be on vacation for 2 weeks so I'd only have 4 weeks
  + *James*: I think we can target 3.1 for those
  + *Graeme*: We will likely be adding more things in the plugins to simplify things like deploying to kubernetes as well

#### Denis
+ I have been working on the native stuff and found instances where it was generating too much code so I need to talk to the GraalVM team about that
+ Also, Sergio, where should I put the documentation on the PR?
  + https://github.com/micronaut-projects/micronaut-aws/pull/1068
  + *Sergio*: There was no documentation on the feature so I don't know how it is supposed to be used
  + *Sergio*: I think the documentation should take priority.  It doesn't have to happen as part of this PR but I think it is important

#### Sergio
+ I'm working on the migration to Reactor.  It is still a draft PR
  + https://github.com/micronaut-projects/micronaut-core/pull/5583
  + There are a few things I want to discuss once I have the tests passing
  + If we really want to be reactive library agnostic, I think there are some static methods in the client that we will have to change around building an http client without injection

#### Cédric
+ The original plan was that I would start working on the GraalVM plugin before it gets to be 1.0 and then build the Micronaut plugins on top of that
+ I will get in touch with you Iván on your PR

#### Matthew
+ Still investigating the warning from yesterday.  I have a few ideas but I'm not entirely hopeful
  + One solution is to have users depend on the JSR, but I'm looking at other options on that
+ After that, I'm going back to the introduction-around issue

#### Burt
+ I've been working on guides
+ I think the Oracle function guide is ready to go even though we hit the snag with GraalVM
+ Working through some testing issues and trying to find a good way to allow for mocking
  + *Graeme*: I think this is a good opportunity to illustrate mocking and also make sure that our libraries are mock-able

#### Palo
+ I started upgrading the Micronaut Kubernetes module for Micronaut 3
  + https://github.com/micronaut-projects/micronaut-kubernetes/pull/314
  + https://github.com/micronaut-projects/micronaut-kubernetes/pull/317
+ I will also take over a PR from someone from the community that was looking to mount config maps as files
  + https://github.com/micronaut-projects/micronaut-kubernetes/pull/282
  + I communicated with him and we agreed on some level of integration
