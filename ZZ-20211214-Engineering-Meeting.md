**Date:** December 14th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ John Shingler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Yesterday I got 3.2.2 out but I had to put in a fix for the Netty native image stuff
  + *Jonas*: The fix you added should work for now, but that is a bug in Netty
  + The 3.2.3 snapshot should be showing on launch shortly
+ Continuing to work on KSP

#### Burt
+ I extracted the tracing module into its own standalone project and have made a lot of progress
  + I've started looking at the other impacted projects and what it will take to update those
  + There will be a coordinate change as part of this
+ Once this is clean I'll be adding the Open Telemetry implementation
+ *Sergio*: Would it make sense to finish the X509 PR first because it is almost done?
  + In order to do that, I still need to research the security rule as well as writing the documentation

#### Iván
+ Yesterday I sent a PR to upgrade Netty and they released a new version
+ I worked a little bit on OpenAPI
+ This morning the GRPC application failed this morning probably because of the Netty upgrade
  + I fixed this
+ The elastic search GraalVM app broke this morning and I fixed that
+ This morning someone on the GraalVM team replied to an issue that I opened a couple of years ago and I'm trying to recreate the issue for them

#### Graeme
+ I have been working on the CDI stuff
  + I updated to 3.2 and found a regression so I put in a fix for that
  + I'm trying to get the interceptor binding rules working which will help us pass a lot of tests
+ I've also been doing some testing for the Log4J stuff

#### Sergio
+ I checked on Friday the AOT module with the sample application that I am writing on Micronaut Live
  + I think we still have some work to do there if we are going public
  + I would like to target Monday next week for the release of this to give us some extra time
+ I spent time yesterday researching the Log4J issue and wrote the blog post and published it
+ I released a new version of the elastic search plugin
  + The elastic search client that we depend on released a new version yesterday too that addressed the vulnerability
+ *Graeme*: One thing we may want to consider doing as a future mitigation is disable JNDI altogether and you have to enable it explicitly
  + JNDI is a recurring attack surface area and is a known exploitable mechanism
  + *James*: I don't think we use JNDI at all
  + *Team discussed making JNDI disabled by default*
    + *Team agreed to disable it for 3.3*
+ I fixed the views BOM that I had broken in a previous version
  + *James*: I think we should release 3.2.3 today to address this
    + *Graeme*: There are a few PRs from me and Jonas that I'd like included

#### Jonas
+ I worked a bit more on porting my generator stuff to serialization next week
+ I also worked on a few issues that I didn't want to wait for over the holidays
+ Yesterday, I noticed that the accept handling is defaulting to the first content type sent in the header which is a bit weird but I don't think it is a big problem

#### Cédric
+ I spent most of my time on the AOT stuff
  + I wrote a blog post that Sergio reviewed, and he found a few bugs that I have been working on
+ I'm also working on the build tool improvements in the meantime

#### Palo
+ Last week I finished the K8S operator
+ Next I will be looking at the generic storage work or something else if there is a bigger priority
  + *Sergio*: Xray needs some help
  + *Palo*: I will take a look at that tomorrow

#### Denis
+ Working on some JDBC and Kafka fixes
  + Right now I'm mostly learning more about it and how it should be implemented

#### Matthew
+ I've been looking at a core issue with optional bodies that aren't quite optional
