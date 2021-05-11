**Date:** May 11th, 2021

## Attendees

+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Matthew
+ Looking into Kotlin issue with a suspended controller function not compiling
  + The code that is throwing an exception during compilation is assignment to a type that doesn't match from 1.3.x
  + There may be a change in how kapt generated code.  I'm going to compare some modern generated code to the older version
  + I think I'll have an answer later today
+ Next will look at principal binding

#### Iván
+ Worked with Sergio the other day on the guides.
  + We have published almost everything
+ Yesterday I started updating modules to the new build plugin and started on cassandra
+ I found an issue with Cassandra on GraalVM and started working on that
+ In the latest version of Cassandra they made a change that broke our GraalVM configuration and I worked on fixing that
+ I also added a Cassandra example application to the CI pipeline
+ Working on adding JDK 16 to the CI pipeline

#### Graeme
+ Working on CDI stuff right now
  + Currently trying to get the context concept worked in
  + I'm also working through the spec and adding tests for each section and fixing bugs when I find them
  + I want to get all the changes we need for CDI Lite into Micronaut 3
  + **James**: Do you think they will publish a library for CDI Lite annotations?
  + **Graeme**: Yes, there will be a library of annotations
+ I have a meeting after this to talk with the CDI group about some things that aren't quite compatible
+ I have a PR waiting for review around implicit bean names
  + James: I'll review that today
+ Also working on implementation for default bean names when a @Named annotation is present
+ Do we want to support something like @Alternative which will automatically inherit the scope and qualifiers of the bean being replaced and it implicitly infers what the type is that it is an alternative for
  + **Sergio**: I think it would be useful
  + **James**: I think it could be nice to have in some situations but it also violates the principal of having a single way to do a thing
  + **Sergio**: We already have some places where there is more than one way to do something like with Spring annotations and Security annotations
  + **Graeme**: I think @Replaces is quite a bit more complicated than CDI
  + **James**: If we want to use this because we want to deprecate @Replaces, that is OK with me
  + **Graeme**: That is why I brought this up.  I can pretty quickly put together an illustration of how this might work

#### James
+ I merged 3.0.x into the branch that I am working on for Jakarta inject but hit some issues due to our re-mapping logic
+ I started a branch where I removed the javax dependency
  + I have all of our code converted but there is a number of gaps in annotation re-mapping
  + These are technically bugs in 2.5 in our Jakarta inject support
+ Someone reported an issue that if you have a method with @ExecuteOn that has a body in Micronaut 2.5 it gets executed on the event loop
  + I should have a release out soon that resolves this
+ There is another issue in 2.5 where if you have @ExecuteOn with IO it pulls two different IO threads to field your call
+ I'm also awaiting the next Netty release to resolve our memory leak issue

#### Sergio
+ We completed the migration of the guides and the ones that are remaining are in PR
+ I have updated all of my repos to Gradle 7 except Kotlin and Views
  + In views I'm having difficulties with the Rocker plugin
+ I spent some time yesterday on the Azure repo to try and understand where we are
  + I wrote a guide on deploying an Azure function and found a number of issues
+ I would like to write a guide for xray

#### Denis
+ I found an issue where if you throw an exception from a filter it results in a timeout exception
  + **James**: Do you know what happens in 2.4?
  + **Denis**: I can check
+ I was working on some bugs in context yesterday
+ Will be looking at some data bugs today
+ I'm still working on some of the performance issues.  Once I get all of my PRs merged I'll re-run my tests
