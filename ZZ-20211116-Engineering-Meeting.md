**Date:** November 16th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Iván
+ Yesterday and Friday I've been working on the access style annotation work
+ This morning I've upgraded our Kotlin GraalVM app to use 1.6 which supports JDK 17 without any hacks, so I removed our JDK 17 hacks as well
+ Now in the middle of upgrading and fixing micronaut grpc due to a dependency that moved
  + I'm having some issues with the build and will probably ping Cédric later for assistance
  + *Team discussed options for fixing a broken build in starter due to a PR merged in Micronaut GRPC*

#### Sergio
+ I talked to Palo regarding the XRay PR and shared the issue I'm having

#### Graeme
+ I have been working on various bug fixes for Micronaut core around generics
+ Now that James has merged the other PR, I can continue with the serialization updates
  + This is getting closer.  It won't be ready for Micronaut 3.2 but should for 3.3

#### Jonas
+ I've been working on HTTP stuff mostly
+ I also wanted to ask about the TOML stuff.  I think it would be pretty easy to implement.
  + I'd like to make a prototype of this for 3.3
  + One thing is we need to do is pick out an implementation for the parsing
+ I'm waiting on a review of this PR: https://github.com/micronaut-projects/micronaut-core/pull/6369
  + *James*: I'll check it out.  It seems like a good thing.

#### Palo
+ I'm adding support for Oracle Cloud Advanced Queueing
+ I saw Sergio's PR for XRay and I hope we will be able to merge that in soon
+ I published the object storage document design and added a link to a discussion thread
  + https://github.com/micronaut-projects/micronaut-core/discussions/6523

#### Cédric
+ I have worked on fixing the docs publication on several modules
+ I started working on a new version of the builds plugin which changes how the docs are generated
+ I wanted to discuss the first AOT release and it depends on the timeline for 3.2
  + From my point of view, I need a release of a milestone or RC for 3.2 so that I can release a version of the plugin against it
  + If we want to promote this feature in 3.2 it means we need to release everything at once
  + *Sergio*: Can you schedule a meeting for demoing the AOT?
  + *Graeme*: Can we do that Thursday during the engineering meeting?
  + *Sergio*: If it is compelling, we could release it after 3.2 but before Christmas so that gives us some time to promote it
  + *Graeme*: I like that
  + *Cédric*: It would also give us more breathing room
+ *James*: What is the status of upgrade documentation for the Gradle plugin?
  + *Cédric*: I need to double check to see if I added documentation for that

#### Matthew
+ I have a PR in for the servlet issue related to Tomcat and the OAuth body
  + https://github.com/micronaut-projects/micronaut-servlet/pull/256
+ I may create a couple of side issues related to this
  + Tomcat works, but Jetty and Undertow still have some issues
  + I'll continue working on those issues

#### Denis
+ Yesterday I fixed some bugs as part of generics and type generations
+ Still working on some data stuff changing how we do expandable parameters for queries
  + I'm trying to avoid pre-parsing the query at runtime to expand it there
+ *Graeme*: Are we doing Micronaut Data 3.2 release this week?  I think it would be good to do at least a minor release with the criteria stuff so that it is available for 3.2
  + *Denis*: Yeah, I can try to do that

#### James
+ I've been reviewing PRs
+ I've been working on bug fixes for core
+ Starting on GRPC Micrometer integration today
