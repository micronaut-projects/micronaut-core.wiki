**Date:** June 24th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ Pavol Gressa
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
+ Updating websockets to match new filter logic which is complicated due to the way that we are handling exceptions
  + I think this will be a good opportunity to refactor the execution of routes
  + I want to wait until project reactor is in to make this change
+ Working on bugs in 2.5.x
+ I'll be out next week

#### Sergio
+ Working on Project Reactor
  + Have a meeting with James after this call to talk about tracing issues
+ Working on some modules

#### Graeme
+ Submitted a PR for the annotation inheritance stuff
  + https://github.com/micronaut-projects/micronaut-core/pull/5643
  + Passes all the tests except for a couple that fail because they assume that the javax annotations should be inherited
  + We either need to make a special arrangement to keep this functionality for the javax validation annotations, or change the way it behaves and document the change
  + Please let me know what you think the right thing is to do in this case
  + *James*: If the author puts the annotation on an interface they must intend for them to be inherited
  + *Graeme*: That is one option to put in a special case for interfaces
  + *Cédric*: You could even have different interfaces with the same methods and different annotations
  + *James*: I think the only case that is concerning is if you have to implement the interface
  + *Graeme*: My preference would be that we don't make a special case for this and accept the more complicated upgrades
  + *James*: That is how I am leaning too
  + *Palo*: I agree
  + *Sergio*: Me too
  + *Graeme*: OK, I'll adjust the tests and document the breaking change
  + *Graeme*: I think we should merge this soon as it will require going through the modules again
  + *Team agreed to review the annotations in the PR to see if they thought any of them would be problematic*
+ It also looks like this PR is failing: https://github.com/micronaut-projects/micronaut-core/pull/5643
  + If anyone knows why that is occurring, I'd appreciate it.  It doesn't seem to be related to my PR as I didn't touch the Groovy code
  + *Matthew*: I can take a look and see if it is related to a change I made

#### Palo
+ I am continuing on the upgrade of the Kubernetes module and found that Micronaut Test hasn't been updated yet, so I'm going to take over the upgrade of Micronaut Test
  + *James*: Where I left off with the Micronaut Test upgrade was that I wanted to update all the versions of the test library dependencies

#### Iván
+ Yesterday I worked on the Gradle plugin
  + Merged a community PR and released a patch version
+ I merged the visitor stuff in core
+ Released a new version of the Maven Plugin
+ Some tests in GraalVM are now failing if they are using H2
+ GraalVM has pushed their release branch so I created the schedules for those branches in our repository so that we will test against their branch
+ The guides tests are failing because of the Oracle Function guide
  + The tests are failing because the project is not being created
+ Sergio released an update for Micronaut Security and a lot of guides are now failing due to that so we need to take a closer look at that change
+ I feel like we need to just upgrade all of the modules to Micronaut 3 because we will find more bugs the more modules we do
  + *James*: I agree.  Especially with this new PR.
  + *Ivan*: Also, with the change of @Introspected not setting the reflective configuration

#### Cédric
+ Worked on the release of the Gradle plugin and worked on the bug that Iván identified

#### Matthew
+ I am continuing work the Micronaut Servlet version for 3.0 and once I finish I'll pick up another one
+ I'll also look at the errors that Graeme mentioned
+ *James*: I have a PR to core that has a failing test, if you want to take a look at that
+ I also need to document the JSR-305 warning issue

#### Denis
+ I'm still working on improving how we generate bean definitions
+ I'm also thinking that we might want to change how we implement generic executable methods
