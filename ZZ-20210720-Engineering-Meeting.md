**Date:** July 20th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Andriy Dmytruk
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Bouncing between several different modules to figure out what isn't working
  + Discovered that the scope for Groovy wasn't correct
+ In the process of upgrading Micronaut Spring
  + This is major because it deals a lot with the qualifiers and scopes
+ Trying to finish up Micronaut Test
  + Hopefully pretty close on this one
+ The function call issue with AWS I think is a problem with Micronaut Groovy which is waiting on Micronaut Test
+ It seems to me that users commonly want to write their own configuration client
  + One of the hurdles that people face is that they have to add a dependency to the discovery client
  + I think we should move the DistributedPropertySourceLocator class from the discovery client to core
  + *Team Agreed*
+ *Team discussed release process for Micronaut 3 with dependencies on modules that aren't yet compatible*

#### Denis
+ I found a problem with Micronaut Data that was broken that I am fixing
  + Added a test to core for this issue
  + Currently updating dependencies

#### Iván
+ Yesterday I upgraded OpenAPI and released this morning
+ I've been fixing the GraalVM applications since a few of them are still using flowables
+ I tried the patch that Graeme suggested this morning for the static resources issue
+ Continuing with the modules upgrade

#### Sergio
+ I worked on module upgrades
+ I worked on the views module and have one test that is failing
+ I worked on refactoring all the guides to reactor
+ I've been working on the AWS module.  We have 3 tests failing there one of which

#### Andriy
+ I've been working on generating Micronaut HTTP Clients from an OpenAPI specification
+ I have a question about Micronaut Security
  + Does OAuth support all of the claim types?
  + *Team discussed that "client credentials grant" would be the only type supported in this scenario*
+ I also think I will need to handle multi-part requests for the declarative client
  + *James*: That will require some larger effort there but I don't think we should focus on it until after 3.0

#### Burt
+ I'm still working on the cloud streaming guide for a webinar on Thursday
  + Will be working on module upgrades after this

#### Graeme
+ I updated the Kafka module and the tests are passing except for the Graal ones because of the provider problem
+ I've been fixing bugs in Micronaut 3
  + Found a bug relating to generics in factory methods
  + Found a breaking change for the Micronaut 3 upgrade
+ I looked into the Micronaut Test issue this morning.  It seems to be a bug in the kotest implementation
  + *James*: I think it is specific to a specific type of spec
  + *James*: I'm going to report that to kotest and I might just downgrade the version and go from there

#### Matthew
+ Picked Micronaut Servlet back up yesterday to implement similar changes to what James did for Netty for filters
  + I'm working through some of the tests and will hopefully have this working soon
