**Date:** Mar 4th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Pavol Gressa
+ James Kleeh
+ Iván López

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Updates to RabbitMQ to allow publisher confirms
+ Almost finished with JSON error handling
+ Plans to deprecate JsonError and create VndJsonError to avoid confusion with new JsonError class
+ Will review and merge starter PRs

#### Palo
+ Fixing bugs in AWS
+ Created example application in AWS
+ Sergio said the examples should be guides instead to ensure they work with the latest Micronaut
+ Team discussed pros and cons for moving example applications to guides

#### Iván
+ Iván was in contact with person from AWS to offered to help with our integration
+ Iván suggested for Palo to contact him (Mark Sailes) on gitter
+ James will contact him to try to set up a call
+ Continuing on guides migration
+ Will release gradle plugin to set `-parameters` compiler option for Java
+ Encountered issue with metadata in 2.4
  + https://github.com/micronaut-projects/micronaut-core/issues/5048
+ Integrating AWS example apps into GraalVM CI

#### Sergio
+ Reviewing security PRs
+ Demonstrated Starter refactor for tests to avoid duplication of templates building
+ Finished with PR to allow features to contribute dependencies in starter
+ Will do a security release tomorrow
+ Will review the JSON error feature today
