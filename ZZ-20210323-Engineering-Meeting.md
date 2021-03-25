**Date:** Mar 23rd, 2021

## Attendees

+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Going through core and removing all of the deprecations
+ One of the things that was deprecated was the reflective bean map
  + One of the things that was deprecated was that we were falling back to reflection if a bean was not introspected
  + We do log a warning when this happens
  + People will need to annotate their stuff with @Introspected
  + **Sergio**: What I am doing is just annotating every POJO with @Introspected
  + **James**: I think Jackson might still be doing some reflection
+ Graeme has a PR on core that adds support for an `@Any` bean scope
  + I disagree with the feature.  I'd like to discuss this at the next engineering meeting that Graeme is attending

#### Sergio
+ There is a company called Novatech that has a Micronaut library for Camunda
  + I could add a feature to starter for this library
+ Released a new version of Micronaut Redis with some bugfixes
+ Working tomorrow on Micronaut views

#### Denis
+ Continuing with Micronaut Data
+ Implementing different bench methods of updating stuff
+ Someone asked about incremental processing.  Will the Gradle plugin include the micronaut annotations?
  + **James**: You have to configure your own annotations, but the micronaut ones will be handled automatically
  + **Denis**: Are you sure?  I needed to add other packages
  + **James**: `io.micronaut` is hardcoded
  + **Denis**: OK, so what would be missing are the javax persistence annotations
  + **Iván**: We could add that in to starter
  + **Denis**: We could also detect it in the Gradle plugin
  + **Sergio**: I think the Gradle plugin should
  + **Denis**: Is there a way we could provide some kind of service that Micronaut Data can contribute to
  + **James**: If there is a mapper in the Micronaut Data processor, it should be adding it to the annotation mapper

#### Iván
+ I've been spending some time with the guides
+ Will created a Kotlin guide last week and GraalVM generation was failing so he and I debugged that
+ Rolling back the changes I did for the distroless stuff in the apps and CI have caused a few problems that I'm looking at now
+ I've been spending a lot of time in the introspection code for multi-modules
  + I think we broke the introspected stuff with GraalVM in 2.4
  + Here is the issue: https://github.com/micronaut-projects/micronaut-core/issues/5164
  + It was working with 2.3
  + I also updated a pet project to 2.4 and saw issues there.  I'm going to try and create a standalone project for that and report another issue
+ My plan is to start updating the plugins to remove the static images
