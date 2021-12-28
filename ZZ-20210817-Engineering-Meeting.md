**Date:** August 17th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Andriy Dmytruk
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Matthew
+ Put in a PR for the deliverable exception to not use the emitter that has already been cancelled
+ Started looking at https://github.com/micronaut-projects/micronaut-core/issues/4751

#### Jonas
+ Have been testing and fixing bugs on my Jackson migration.
  + Have been hitting limits of the class element generics
  + Have had some tests fail because wildcards aren't supported fully

#### Sergio
+ Worked on documentation around people who need to read from the body in an HTTP filter
  + It is possible to do something like this with AOP around the controller, but it is a bit of a hack
    + https://github.com/micronaut-projects/micronaut-security/pull/756
+ Documented the use of the @FunctionClient in Lambda as well and found an issue related to that
+ I added the rxjava and reactor http clients to the bom

#### Burt
+ Working on the OpenRewrite stuff and the guides

#### Iván
+ Updated the builds to use JDK 16
  + There are a few modules where it is still failing
+ Have been working on OpenAPI issues
+ Have been upgrading all of the modules to the latest RC1.  I have merged all of the PRs and fixed some of them
+ I listed some errors that aren't working correctly for the upgrade
  + https://github.com/micronaut-projects/micronaut-core/issues/5607#issuecomment-900220636
+ I found a regression and opened an issue in core
  + https://github.com/micronaut-projects/micronaut-core/issues/5995

#### Denis
+ Currently working on the CDI Spec

#### Palo
+ Last week I started finishing with the Kubernetes PRs
  + Reactive updates are merged
  + I noticed that not all the tests are being run in GitHub actions and that made us miss some things in the Micronaut 3 upgrade
  + I don't think this module is ready yet for Micronaut 3 but I hope to have it fixed soon

#### Andriy
+ I got my PR to OpenApi-Generator client merged and am now working on the server part
  + *Team discussed documentation / guide potential of this change*

#### James
+ Have been doing bug fixes and merging/reviewing PRs
+ Plan is to go through the modules to release GAs that depend on RC
+ Next steps is to release core and starter
+ Also need to write a blog post
  + *Team discussed contents of the blog post*
