**Date:** Apr 20th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Pavol Gressa
+ Graeme Rocher
+ James Kleeh
+ Iván López
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Working on issues with memory leaks
+ Finished adjustments to build plugin PR in starter
+ Plan to release 2.4.3 today/tomorrow

#### Palo
+ Micronaut showcase on Oracle cloud
+ Converting / deploying 10-12 microservices
+ Redis issue still in progress

#### Sergio
+ Will try to fix servlet build and release

#### Iván
+ Finished http to https redirect
+ AWS bug with deploying functions with maven
+ Had a discussion with Mark from AWS and learned improvements to deploying to lambda
+ Tested a simple app and experienced a reduction from 12 to 7 seconds in cold startup
+ Found a regression with 2.5 and Consul/Eureka. The relevant change was rolled back
+ Discovery client needs upgraded. The PR is failing. Asked James to look at it
+ Will work on improvement in Maven plugin

#### Denis
+ Working on R2DBC issues
+ Micronaut data bugs
+ Profiling our Netty Server

#### Graeme
+ Bug fixing with thread selection. Changing to use observeOn for Flowables returned from controllers
+ Found issue with thread selection tests

### Memory Leak Discussion
+ Discussed PR that resolves a memory leak but prevents the body to be read in filters in some cases.
+ The group decided the PR should target 2.5.x. James will rebase and document the change.
