**Date:** December 9th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Looking into an issue with a request timeout which is only happening in an extremely small number of cases
+ Made a lot more progress on KSP
  + Adding in more tests from the other modules
  + Tricky because a lot of things like Kotlin.any cannot be referenced
+ Released 3.2.1

#### Iván
+ Have been catching up on emails and notifications
+ Upgraded some modules to the new build plugins and released new versions
+ This morning I fixed a couple of tests that were failing the in GraalVM apps
+ I will continue upgrading more modules to the latest versions of the build plugins
+ I have this pending PR that I would like Graeme and James to review before vacation
  + https://github.com/micronaut-projects/micronaut-core/pull/6620


#### Sergio
+ I worked on the email and AWS modules and I'm working on the views module now
+ AWS pinged me to say that they are planing on doing a major release of the lambda library that will remove Jackson and allow libraries to provide their own serializer
+ I tried to bind some of the JSON samples they have to a controller, where they have some keys that start with capital letters
  + I saw a setting in Jackson that allows for case-insensitive reading for this purpose, but our object mapper doesn't have a configure method
  + *Graeme*: You can specify a naming strategy when you declare the annotation on the type
  + *Sergio*: I will create an issue with an example that works with Jackson that doesn't work with our object mapper

#### Graeme
+ I have been progressing the serialization stuff and doing some benchmarking against jackson and getting similar results
+ They are getting close to finishing the CDI spec so I've been updating the CDI project to the latest beta version of the spec
+ Jonas submitted a PR for Netty and Native Image and could use a review from James
  + *Team discussed memory footprint improvements and startup-time changes introduced by this PR*

#### Burt
+ I'm going to resume the X509 updates
+ I'll also be looking at our tracing module and open telemetry

#### Cédric
+ I've been working on the AOT announcement blog post which I shared with Sergio
+ I'm also looking at the PR from Jonas and investigating the resource usage differences.  From my perspective I'm not seeing much difference

#### Matthew
+ Working on issues in Micronaut Core
