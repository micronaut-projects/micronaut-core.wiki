**Date:** Apr 27th, 2021

## Attendees

+ Graeme Rocher
+ James Kleeh
+ Iván López
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Working on Starter
  + Fixing the build and moving over dependencies
+ Released 2.4.3
+ Working with Netty on version 5 and the way that buffers work
  + **Iván**: Do we plan on using Netty 5 anytime soon?
  + **James**: It isn't out yet, but they are making proposals on changing the buffer API and I want to make sure it works for our use cases
+ Finish things up for 2.5 this week
+ After 2.5, I will get into the RxJava Reactor change
+ The 3.0.0-M1 release will require some new containers in GCP in order to get it added to the starter UI

#### Iván
+ I added Micronaut 3 to the Graal CI and they were working
+ I opened an issue because there is a warning when compiling Micronaut 3
  + https://github.com/micronaut-projects/micronaut-core/issues/5323
  + **James**: I think this has been there for a while
  + **Iván**: It doesn't show up with Micronaut 2.5
+ I merged a number of PRs in the Maven Plugin
  + I updated Jib and the docker container to JDK 16
+ I also released a patch version of Liquibase
+ I saw Alvaro's comment about not hard coding the Graal version in the Maven plugin and I think that is a good approach
  + James: I think that is good too
+ There is one more issue in the Maven plugin that I will continue to work on

#### Denis
+ I'm continuing with benchmarking
  + I'm creating a benchmark project that runs on Oracle Cloud
  + I'm looking at optimizing workers per thread
  + I'll be profiling this
  + **James**: One thing to consider with the tech empower benchmark is that it runs on a variety of hardware
+ I have some performance improvements.  Should those be in 2.5 or 2.6?
  + **James**: There probably won't be a 2.6.  After 2.5 we will be focusing on 3.0

#### Graeme
+ Sent a PR to starter to remove the testcontainer images for Oracle.  I think the user needs to provide the images
  + **James**: Does the PR include a message in the README?
  + **Graeme**: No.  If the image is missing, testcontainers does exit with a reasonable error message
+ I'll be getting back to the Micronaut 3 stuff soon
