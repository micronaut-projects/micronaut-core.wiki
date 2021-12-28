**Date:** November 9th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Pavol Gressa
+ Jonas Konrad
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Sergio
+ Finished the PR for JWK caching
  + https://github.com/micronaut-projects/micronaut-security/pull/823

#### Jonas
+ I added a PR to affect quite a few people as it changes the URL methods to URI
  + https://github.com/micronaut-projects/micronaut-core/pull/6494
    + There are overloads in place for now but we should remove the URL methods in 4

#### Palo
+ Finished some Micronaut Starter features related to Kubernetes
+ Now I'm finishing some discovery features
+ I have also completed a draft of the generic object storage implementation and will sync that with Graeme
  + I will be sharing the draft with the team this week

#### Denis
+ Working on BSON serialization implementation

#### Matthew
+ I'm looking at a servlet issue with OAuth2
  + The google OAuth2 guide wasn't working with Tomcat and some of that has to do with Tomcat not being asynchronous and reuse of the request object before Micronaut was done with it

#### Graeme
+ Working on the serialization stuff and am almost finished supporting most Jackson implementations
  + I also need to write some tests, especially for generics
  + I will also need to update the MixIn annotation to support this
  + By the end of next week I think I'll be in a position to start writing documentation
  + I don't think it will be ready by Micronaut 3.2
  + *Sergio*: Is the goal to remove Jackson completely?
  + *Jonas*: We can't remove Jackson Core in the short term because we are dependent on its asynchronous parser for the time being
