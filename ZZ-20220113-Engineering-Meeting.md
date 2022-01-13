**Date:** January 13th, 2022

## Attendees

+ Cédric Champeau
+ Andriy Dmytruk
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ John Shingler
+ Denis Stepanov
+ Tim Yates

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ I've started the bean stuff for KSP and I'm trying to use the element API as much as possible so that we could potentially use this as a template for the other implementations to do the same thing
+ I've been working on debugging the annotation stuff with Denis that we can discuss in more detail after everyone does their update

#### Jonas
+ I worked on the duplicate response bug most of yesterday and some other HTTP stuff
+ Someone at Oracle found a bug with static resource looking that Graeme fixed and I added a test case for it
  + Can that be merged today?
  + *James*: Yes

#### John
+ I'm adding Groovy and Kotlin to some of the guides that only have Java

#### Iván
+ I've been working on the OpenAPI module and there is an issue I'd like to discuss with the team
  + I'm working on making sure that the openapi annotations takes precedence
  + I'll need to introduce a breaking change to fix this because we are always including a 200 response
  + I want to ask the team, but I think if you declare any HTTP Response code with OpenAPI they need to declare all of the status codes including the 200 one if applicable
  + *Team decided that having the user define all status codes was acceptable with documentation*

#### Graeme
+ I've been looking at this static resource loading issue this morning and sent a PR for that
+ I'm working on a PR for Micronaut Launch for Micronaut Serialization support
  + I was thinking about adding logic to the build to remove Jackson when you use it, but I don't think it is the right thing to do
  + I think we should wait for Micronaut 4 and remove it as a dependency
+ I assigned some issues to myself around the custom scope stuff

#### Andriy
+ I've been finishing the PR for OpenAPI generation server
  + I still need to write the docs for this
  + *Graeme*: I also think a guide would be good for this as well

#### Palo
+ I finished the Kubernetes documentation for the operator
+ I am working on the build plugins
+ There is an open PR I have from before Christmas

#### Denis
+ Yesterday I spent some time addressing some issues in the Mongo PR
+ I fixed some stuff around rejections
+ Today it is time to address some compilation issues

#### Cédric
+ I have worked on the Gradle plugin for Micronaut to refactor the architecture to make it possible to have a minimal application and library plugin
+ There is a 3.2 version of this plugin that is waiting for some changes
+ There is a change on the launch project to enable the build cache
  + I refactored the build to support the build cache and submitted a PR to James a few days ago

#### Matthew
+ Closed an issue on docs yesterday
+ I'm working on another issue for field configuration for map format

#### Tim
+ Yesterday I was investigating an issue around setting up a function bean around consumer
  + I don't think this is valid anymore
+ I moved on to filtering out health and similar endpoints from the
+ I also looked at getting native lambdas working on the M1 and I think there are some issues that we will struggle to overcome
  + *Team discussed current implementation and options to work around*
