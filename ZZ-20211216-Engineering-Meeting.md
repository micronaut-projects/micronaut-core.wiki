**Date:** December 16th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ John Shingler

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ I did a new release for the views module
+ Made a lot of progress on KSP and updated the tests
  + Once this portion is complete I'll move on the the Bean parts

#### Sergio
+ I spent most of my time working with Cédric on the AOT module
+ Also looking at optimizations for OpenID configurations
  + *Team discussed trade-offs of retrieving open-id configurations at build-time*

#### Cédric
+ I have released a new version of the Micronaut build plugins which includes making the cache available for everyone
+ I identified a bug where Micronaut is reading configuration for environments that aren't enabled and have a fix ready

#### Graeme
+ I am working on CDI again and currently trying to figure out a problem where if you annotate a method dynamically and one of the methods you annotate is also on the super class then the change isn't detected.
+ Yesterday I sent a PR for a potential solution to the issue about memory going up
  + It isn't actually a memory leak
  + Basically the way Netty works is if you don't allocate a Xmx setting it just sets a percentage of memory
  + Quarkus overrides the Netty settings and sets it to 1 in order
  + I don't think we should change the default because it could change the behavior of people's apps
  + 1mb is probably enough for a JSON message interchange
    + *Iván*: On Linux at least with and without your change there is a consistent increase of 4mb per request
    + *Team discussed performance trade-offs of limiting buffer size and the number of buffers*

#### Iván
+ I spent all day yesterday with Cache
+ I tried to make the Hazelcast guide that Sergio wrote work with GraalVM and we were able to make it work
  + For this app it works, but users will need to manually add other classes to the serialization config
  + *Team discussed options to build in support for this type of configuration*
+ I also tried to apply the new build plugins to the module and now one of the tests are failing because a Bean is not found but it is there.  I think I'm missing something easy
+ This morning I implemented Graeme's comments on the cache PR
+ I am going back now to the build-time initialization that we have in a bunch of modules.  I will start with the views to try and change that to runtime initialization

#### Matthew
+ I have been looking further into bindings with Optional bodies
  + There is a specific situation where we are trying to convert a Netty byte buffer to a Optional native java byte buffer and it is taking a path where to converts it into a String first
  + I think we need to update the conversion loop a bit to check if something is an Optional

#### Palo
+ I am still working on the documentation for the Kubernetes operator
  + *Team discussed naming these "operators" vs "controllers"*
+ Burt also sent me a note about "Push to GitHub" not working on starter if you have 2-factor auth enabled
