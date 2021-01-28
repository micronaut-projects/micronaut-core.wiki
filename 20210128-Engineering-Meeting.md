**Date:** Jan 28th, 2021

## Attendees

+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ Dean Wette

## Agenda

+ Current Development Activities
+ Review of "Under Consideration" issues
+ Open Discussion

### Current Development Activities

#### Álvaro
+ Found a bug this morning in core related to a recent change where we were excluding some environment variable from k8s
  + Sent a PR and it has been merged
+ Continuing work on OpenAPI
  + There are two or three different issues regarding auth support that I am looking at
  + Did a patch release because the existing one had a bad pom

#### Iván
+ I've opened a few issues regarding JDK 11 and GraalVM
+ Have been looking at the Distroless image instead of Alpine as we discussed in chat and it works
  + I can make these changes in the CI to see if this works across all the applications and we can decide if we want to make this change
    + **Álvaro**: How large is this image compared to the alpine image we've used before
    + **Iván**: The Distroless Debian is 21MB and the alpine one is 18MB
    + **Álvaro**: Why aren't we using the Java version of the image?
    + **Iván**: We aren't running Java applications for this
    + **Graeme**: The CC one that we are using is made for native binaries like Rust and Go which is the same that we are targeting with native image
+ Working on the Guides migration.
  + Working on the Consul guide
    + Java version is working.  Will update with Groovy and Kotlin

#### Graeme
+ Noticed that Sergio filed an issue about bean introspections that we should discuss
  + Sergio stated that we should be able to set a NotNull property to Null but I think that breaks the contract
  + I'll have to discuss that with him to see if I understand him correctly
+ Dennis has sent a couple of PRs to Micronaut Data.  One of the PRs is for persistence events
  + Need to review these.  He has made a good start
  + Also, now that 2.3 is out, I want to take advantage of the copy constructor stuff and the better support for records

#### James
+ Started to do a git bisect on a Netty issue and found that the commit that caused it to fail was changing the default thread selection back to auto
  + Changing it back at that commit worked, but putting that setting back on current doesn't work so I need to do another bisect
+ Preparing for a Micronaut Data talk
+ Preparing some content for the planning meeting tomorrow
  + Everyone please do some prep prior to the planning meeting on what you would like included in 2.4

#### Dean
+ Working on the cloud integration for starter
  + Added retry on a number of those cloud tests and things seem to be passing
  + Some of these integration tests we generate a project and then build it with a test task and we get a failure because things timeout pulling from Maven central
+ Discovered a problem with Flowable where if the emitter onError method is invoked to throw an exception we are getting an erroneous status of OK and the exception message is "Empty body".
  + Created a simple Spock test to replicate it and created an issue for it (#4862)
  + **Graeme**: This is a known issues with HTTP 1.1.  Basically the first thing we do is send the response headers so if something fails midstream there isn't much we can do about it
  + **James**: This is a bit different as there are no items returned from the Flowable.  I think the issue is it is committing the response headers before anything is sent at all
  + **Graeme**: That sounds like a bug
