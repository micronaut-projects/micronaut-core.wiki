**Date:** September 30th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Bootstrap Discussion
+ Current Development Activities

### Bootstrap Discussion
+ https://github.com/orgs/micronaut-projects/teams/core-developers/discussions/129
+ *James*: I looked at the code that Denis submitted
  + Sometimes I'll get messages from Gitter stating that people want to load in properties from their own custom configuration client and when they do that it doesn't work because they don't add the discovery client dependency.  So it has been a long-term goal of mine to move that class into core
  + I do think that Denis's fix is a good one for now until we change that in Micronaut 4
+ *Graeme*: I'm glad we could come to a conclusion that solves both the performance and functional concerns
  + In general, this raises for me that we may need to bring up with the TAB on coming up with a process for resolving disputes
  + It might be worth bringing up in the next TAB meeting if a new process should be in place
  + I think the Apache model may be a bit extreme for us, but the CDI model might be a better fit

### Current Development Activities

#### Jonas
+ Working on JSON handling
  + The resource classes need annotations for special cases like the links and resources classes
    + I'm not sure why that was done without annotations, but I've added a PR that adds them that should have no impact
  + The other change was a minor thing that sometimes stop generic types for some reasons
  + My next step is to create a core project and attempt to use these items to see if there are any problems

#### Iván
+ I've been working on a few OpenAPI issues and released a new patch version
+ I'm also reviewing a few PRs with a few modules
+ A user reported an error with Micronaut Data JPA using GraalVM and Maven and he saw that he needed to add back the GraalVM annotation processor in his Maven build.  I didn't know we removed that from launch and I wonder if that was a mistake that we did so.
  + The GraalVM feature doesn't add anything to Maven.  It just adds a line to the README
  + *Graeme*: That seems like a bug
  + *Iván*: I will report that issue and then fix it

#### Sergio
+ I have submitted a PR for Security which removes the management API dependency and have made it compile only
  + This should solve the issue where if you add security the endpoint is automatically exposed
+ There was an issue a user reported where a module configuration file wasn't being overridden by the users config
  + *James*: Modules should not be shipping with configuration files.  We have a general gap of not providing much support to people that want to create Micronaut libraries
+ I fixed a bug in starter in which the rocker gradle plugin doesn't support Gradle 7
+ I added a feature in starter to introduce the markdown links in the readme file for all of the features
+ Created a few issues in JAX-RS for some features that we don't support
  + *Graeme*: For the next version of JAX-RS, I would like for us to completely implement the spec
+ I've been going through RX2, RX3, and problem-json modules and have been reviewing PRs

#### Graeme
+ I sent a PR to add support for a few things that we need for the CDI language model API
  + Adds support for the receiver type
+ I reviewed Jonas's PRs along with Denis if you want to take a final look James
+ I'm working on another CDI requirement to match interceptors by annotations

#### Denis
+ Worked on the bootstrap issue and submitted a PR
+ Someone sent in the following problem in Micronaut Data when they are using Groovy with a generic repository type like CrudRepository it calls the wrong method in some cases
  + https://github.com/micronaut-projects/micronaut-data/issues/1186

#### Cédric
+ Still working on build time optimizations and I'm trying to product-ize the spike that I have
+ I started pushing some PRs to integrate with the Gradle Enterprise instance
