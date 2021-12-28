**Date:** October 5th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Iván
+ Working on OpenAPI issues
+ Found an issue with GraalVM
  + https://github.com/micronaut-projects/micronaut-core/issues/6267
  + *James*: I have some ideas on how to address this
  + *Jonas*: We could add the old constructor back temporarily
+ Found an issue using Lombok and Maven and it has been fixed and merged
+ Currently working on an issue from the guides

#### Denis
+ I've been working on Micronaut Data
  + I'm working on an implementation of the Criteria API
  + I also want to be able to override existing method finders

#### Sergio
+ I wrote a guide about Google Cloud Functions
+ Completed the AppEngine Guide and added the Maven part
+ I'd like to add a feature to starter with a appengine feature
+ I've been working this morning on a regression that we have in the AWS module
  + This might be present in all the function modules.  I'll need to check that out

#### Palo
+ Working on updates to kubernetes service discovery to make it integrate better

#### Jonas
+ I've been working on an H2C issue:
  + https://github.com/micronaut-projects/micronaut-core/issues/5005
  + *James*: I think that H2C is deprecated and Netty 5 will not support it
  + *Jonas*: Yes, I think that it will not be supported for http3 as well
  + *Jonas*: This is broken for the client as well when using a non-encrypted call over http2
  + *Jonas*: I also found that the streaming client isn't working correctly for h2c
+ I found another issue during debugging this commit:
  + https://github.com/micronaut-projects/micronaut-core/commit/6bc3de16533966dd95084c0e544ea7c0f6e3056a

#### Graeme
+ Presented at JCon about Micronaut 3
+ I'm reviewing Jonas's build-time JSON work and plan on building on that
+ Can we update Launch to allow JDK 17?
  + *James*: I think if we add it to the enum it will show up as an option
  + *Iván*: It won't work if a Kotlin user tries to use JDK 17
  + *Team discussed options for handling Kotlin and JDK 17 combination*
    + We will add JDK 17 and return an error if someone tries to create a project with the combination of Kotlin and JDK 17

#### Cédric
+ I'm working on a new release of the native plugin for GraalVM that will include improvements in the Maven and Gradle plugins
+ Also working on build time optimizations and will push a branch soon to share the things that I've been doing

#### James
+ I've been working on bug fixes and preparations for the 3.1 release
+ I'm planning on releasing 3.1 today or tomorrow.  Likely tomorrow
+ Scheduled a planning meeting on Friday for 3.2.  If you can't attend, please let me know the items that you'd like to be considered
