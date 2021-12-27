**Date:** June 17th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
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

#### Graeme
+ Working on the change for CDI for destruction of dependent objects
+ Sent a PR to the Kafka module to remove the use of custom scope
+ Sent a PR to the GRPC module to remove the use of custom scope
+ Found instances of javax in both modules as well
+ May change the interface of custom scope in order to align it a bit with the way that CDI behaves

#### Iván
+ Worked with Sergio on Gradle Plugin changes and everything seems to be working
+ Created epic issue and issues in each module for the Micronaut 3.0 upgrade
+ Switched to Reactor in the RabbitMQ module and discovered issues with a dependency on the micrometer module so I switched focus to the micrometer module
+ In the micrometer module, there are just a few classes that use Single and Flowable and I changed those to Mono and Flux.  That should be all I need to change correct to release a minor version?
  + *James*: It would need to be a major version
+ Continuing to update modules

#### Matthew
+ Been looking into an issue that arose from removing the javax dependency
  + *James*: Did you find any compiler options that would allow those warnings to be ignored?
  + *Matthew*: You could but you would ignore warnings that you don't want to
  + *Graeme*: What happens if you put the javax dependencies on the annotation processor classpath?
  + *Matthew*: I will try that out and see what that does
  + *James*: If that works, we have a checkstyle rule about importing javax classes, so make sure that applies to wherever else you apply the dependency
  + *Graeme*: The other option is to completely remove those dependency annotations
+ Looking into bad cast issue with AOP Access Writer

#### Cédric
+ Been working on the Gradle plugin and am testing a PR that I think is close to merging
  + *Iván*: I think we need to release a new minor version.  I can do a release with you tomorrow morning

#### Burt
+ Have been working through mocks required for Oracle Cloud testing
+ Once that is done I'll be able to update the guide and have a proper test for the new functionality
  + *Graeme*: We've got a lot of questions from Lambda users as well about how to mock things so it will be good to have information out there on how to do this

#### James
+ Worked on the starter build yesterday
  + The GitHub actions we were using to set up GCloud were deprecated so I switched to the new ones
  + I updated it to use the new secrets for the next version
+ Hoping to do a 3 M2 release this week
