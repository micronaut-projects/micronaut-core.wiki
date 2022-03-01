**Date:** March 1st, 2022

## Attendees

+ Sergio del Amo Caballero
+ Andriy Dmytruk
+ James Kleeh
+ Jonas Konrad
+ Matthew Moss
+ Álvaro Sánchez-Mariscal
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov
+ Tim Yates

## Agenda

+ Current Development Activities
+ Native Image Smoke Tests

### Current Development Activities

#### James
+ Released 3.3.4 yesterday
  + Noticed that we broke native image in the 3.2 branch so I included the fix for that in the release
+ I have AOP mostly working in KSP now but the defaults limitation is preventing more than a few scenarios from working with KSP

#### Sergio
+ I worked on XRay on Friday and I think that is ready for review
+ I was checking the guides for x509 and will soon merge and publish that

#### Tim
+ Yesterday I was looking at the guides changes that went in and pushed a fix
+ I think I resolved the dates being sent in native format card
+ There is a bug in Micronaut Kubernetes where bean creation event isn't being sent

#### Álvaro
+ I've been addressing some sonar issues
  + One of the things I would like to mention is that I set a more relaxed default for code coverage in the builds because not everything was hitting the 80% mark.  I'll be adding some tests as well
+ The AWS guide is ready to be published
+ *Team discussed issues with getting cookie properties*
  + https://github.com/micronaut-projects/micronaut-jaxrs/pull/197/files

#### Andriy
+ I will push the OpenAPI client guide today
+ I will also be ready to push the OpenAPI server guide

#### Denis
+ I released an update for Micronaut Data 3.3 that includes integration for MongoDB
  + Also includes some other fixes as there hasn't been a release in a while
+ I'm starting to work on the CDI stuff for Micronaut

#### Graeme
+ I'm reviewing some security data and there is an issue where any authenticated user by default can access management endpoints
  + *Team discussed default behaviors of management endpoints with Micronaut Security*

#### Matthew
+ I'm finishing up the disposal ordering and need to finish up some final tests

### Native Image Smoke Test
+ James: I think we need to have a native image smoke tests as part of core
+ Graeme: Agreed
+ James: This should be pretty easy to do
+ Denis: We already have this in some modules
