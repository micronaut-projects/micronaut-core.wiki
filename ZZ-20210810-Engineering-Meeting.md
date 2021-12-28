**Date:** August 10th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Andriy Dmytruk
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Sergio
+ Working on the views module.
  + Including working with someone from Soy to get support added in for that
+ Submitted a draft PR for logstash
+ Submitted a PR to the guides for a callout macro
  + https://github.com/micronaut-projects/micronaut-guides/pull/419

#### Denis
+ Working on implementing events for CDI
  + The basic parts are done
+ I sent in a PR with some improvements to annotation metadata
  + https://github.com/micronaut-projects/micronaut-core/pull/5953
  + This broke some tests and I'm looking into why

#### Iván
+ Yesterday I fixed a few issues with the security GraalVM
+ Released new versions of flyway and liquibase
+ Working on issues in OpenAPI

#### Jonas
+ Working on a databind replacement
  + Encountered some difficulty with Groovy support, but I have a workaround
  + Also submitted this PR: https://github.com/micronaut-projects/micronaut-core/pull/5957

#### Matthew
+ Working on the Azure app library conflict issue

#### Palo
+ I'm now trying to finish the updates for the Kubernetes module

#### Burt
+ I spent a lot of time working on the openrewrite stuff and that seems pretty stable at this point
+ I'm still chipping away at the sample app that has all of the changes that you might want to make for moving from 2 to 3

#### Andriy
+ I've finished some tests for OpenAPI generator
  + I'll reach out to them to get some feedback
+ James, can you review the query format PR again?
  + *James*: Yes.  Once we get RC out, I'll take a look at it

#### James
+ I was planning on doing an RC yesterday but I got the news that things weren't working with servlet and GCP.
  + If I get those working today, I'll do the RC release
  + ***Team discussed support of @Status annotation in Servlet***

#### Graeme
+ ***Team discussed changes coming in JDK 17***
