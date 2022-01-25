**Date:** January 25th, 2022

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Andriy Dmytruk
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ John Shingler
+ Tim Yates

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Got the blog post for 3.3 ready
+ I also made some progress on KSP
+ Merged and reviewed some PRs
+ The hope is that we will release 3.3 tomorrow
  + If there is anything out there that you want in 3.3, please get it in today

#### Burt
+ I'm finishing up the tracing stuff in core and I'll get that in today
+ I've been working on some guides
  + We've been working on doing cloud-agnostic guides
  + *Sergio*: Please work with me on scheduling

#### Sergio
+ I added a BOM module to Security and Problem JSON
  + I need to do a PR adding those BOMs to core
+ I tried to upgrade Micronaut Email and found a regression in the validation part of Micronaut Core

#### Andriy
+ The OpenAPI team will review my PR this week
+ I've been working on the generics validator PRs that I started a while back

#### John
+ Working on a common guide as Burt was describing

#### Jonas
+ I spent some time yesterday debugging the core nullable issue with Denis
  + I still think we should stop the copying of the Nullable stereotype in core, but it isn't causing an issue any longer
+ I merged the access logger things that we discussed in the last meeting
  + There was another build failure there and I noticed while debugging that we do not match HTTP2 streaming responses a stream ID
  + It is now completely finishing one response before starting another which isn't ideal but it isn't buggy

#### Graeme
+ Friday I wrote a blog post on Micronaut Serialization
  + It looks like that will be published in a week or so or at least that is what I've heard from the people that run the GraalVM blog
+ I helped diagnose the issue with the null thing this morning
+ I'm going to learn the guide infrastructure and will write a guide on Micronaut Serialization
+ Denis is also going to work on a blog post on Micronaut Data MongoDB
+ I was looking at the email support and that is pretty cool

#### Iván
+ I finished a lot of OpenAPI issues and this morning I released a new version
+ I also released patch versions of flyway and liquibase yesterday
+ Today I'm working on an issue for Kotlin support

#### Tim
+ This morning there was a report that we are missing a code snippet for one of the documentations
+ There was a issue reported that users cannot use `${` in their configuration
  + https://github.com/micronaut-projects/micronaut-core/pull/6786
  + *James*: I don't think we can introduce this change into the 3.3 line because it is likely a breaking change for some applications
  + *James*: We can do that in 4.0, or we can do something like this:
    + `${dollar}`
+ I've picked up an issue where if you have an incorrect enum the application shouldn't start

#### Matthew
+ I put up a PR for the field annotation metadata which had a failure with GraalVM that I will investigate
  + I saw your comment Graeme and I will look into that
