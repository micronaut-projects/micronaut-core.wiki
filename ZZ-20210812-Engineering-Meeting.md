**Date:** August 12th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ Andriy Dmytruk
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

#### James
+ Released Micronaut 3 RC1 without any issues yesterday
+ Ran into an issue where @Typed on factories and I changed the validation logic to fix it.  I would like Denis or Graeme to review the PR

#### Graeme
+ Have been reviewing current state of CDI TCK with Denis
+ Will we be releasing all of the modules before the GA release?
  + *James*: Yes, I think we need to release GA versions of the modules first
  + *Iván*: That means that the modules will depend on RC1
  + *James*: That is correct

#### Burt
+ Have been working with guides
+ Have been coordinating with the openrewrite team
  + We will need to coordinate our metadata
+ I am having difficulties getting native image working with functions

#### Iván
+ I have been working on OpenAPI issues
+ I have been updating the CI builds to use JDK 16
  + Some do not work, and I had to do a hack to get it to work with Kapt
  + https://github.com/micronaut-projects/micronaut-openapi/pull/546/files#diff-0d634959c8276ae976e39ba475e63d0b9ec27824470c79f1971f58fe37c46325R47-R50
  + **Team discussed supporting various JDKs in the modules**

#### Denis
+ I am working on integrating the CDI TCK

#### Matthew
+ Yesterday I completed the Amazon file conflicts
+ I'll review my next assigned issues today or tomorrow

#### Sergio
+ I have been fixing the broken links in Micronaut Core
  + It seems that all of the configuration properties are generating broken links
  + I think we should put in a link checker in the build that checks the documentation
    + In the past we didn't do it because we didn't want to make the task take longer
    + *Graeme*: I think we can add it as long as the step is optional
    + *James*: I think we should add it to the snapshot workflow and then we can see that it failed and publish another snapshot
+ Working on updating the AWS documentation for function client and function bean

#### Jonas
+ I have been working on an issue with generic injections

#### Andriy
+ I have finished the tests for OpenAPI generator client
