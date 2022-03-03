**Date:** March 3rd, 2022

## Attendees

+ Sergio del Amo Caballero
+ Andriy Dmytruk
+ James Kleeh
+ Jonas Konrad
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Tim Yates

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Have been doing PR reviews and progress on KSP

#### Sergio
+ I merged the OpenAPI server PR Andriy.  Please check it out before we tweet about it
+ I am working with some other
+ I published a minor release of the GCP module
+ I published a minor release of Micronaut Security
+ I prepared a draft guide for MQTT and will be releasing a minor release for that with the BOM change

#### Andriy
+ I create a client OpenAPI guide
+ I also made some updates to the OpenAPI generator

#### Jonas
+ I worked mostly on Sonar stuff
+ There was another issue with the non-null stereotype that I made a PR to fix the issue in core
  + *Team talked through annotation mapper / transformer strategies for situations like this*

#### Tim
+ There was a problem with the docs for Micronaut Test that I fixed
  + I also updated the build infrastructure
+ I added the GCP BOM into 3.4
  + I'm working with Cédric on some difficulties I've had with this
+ An issue has come in with someone proxying an SSE endpoint where if you hit the proxy with chrome it works but if you hit it with JavaScript it does not work

#### Matthew
+ I have a PR created for the executable method processor that I put back in draft because there is a test that wasn't testing what I thought it was so I need to figure that out
  + Otherwise, I have one holdup in the automated tests

#### Graeme
+ I'm going through the security stuff
+ I sent a PR for some SonarType issues
+ I sent another PR with some wording changes to add some warnings against what sort of things should not be stored in source control
+ I'm starting to pick up work on CDI again

### Release Cadence
+ *Team discussed alternate release cadences that provide more of a opportunity to test new items before official release*
