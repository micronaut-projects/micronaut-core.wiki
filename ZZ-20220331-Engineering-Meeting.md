**Date:** March 31st, 2022

## Attendees

+ Cédric Champeau
+ Andriy Dmytruk
+ Pavol Gressa
+ Jonas Konrad
+ Dan Hollingsworth
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ John Shingler
+ Tim Yates

## Agenda

+ Planning and Technical Discussion

### Planning and Technical Discussion

#### Sergio
+ I released 3.4.1 today. And yesterday I worked in the Micronaut AWS Lambda integration and deliver the last day of the training

#### Cédric
+ Did a new release of the Gradle plugin with bugfixes and we agreed to change the plugin behavior in 3.4 to recognize that we have two different types of functions which makes a difference in the native image that we generate
+ Investigated a number of bugs in the Gradle plugin and native build tools
  + There was a bugfix with spaces in paths for Windows and Linux and then discovered that the same bug exists in the temp directory
  + There will
+ One problem with native build tools is the way we release is taking longer that I would like
+ I've done some triaging of the Micronaut Gradle Plugin bugs in GitHub issues

#### Tim
+ Yesterday I was looking at the AWS module trying to get Jackson out of it
  + The Alexa memory model uses Jackson builders a lot which we don't support
  + I've left Jackson in the Alexa stuff for now
  + There is an issue when a hateos response is coming back entirely empty
+ I went back to the Micronaut Data Guide for MongoDB and it doesn't seem to work for Maven due to a dataprocessor order
  + I'm doing a fix for starter so that the order of the data processor is correct
  + *Team discussed potential fixes for this issue*

#### Dan
+ I was trying to figure out how to add dependencies in the guides and learned more about how it works
+ Sergio has a draft PR for AWS lambda events serialization that I'm reviewing now

#### Graeme
+ I'm working on the CDI build-time extension spec currently with custom qualifiers and scopes
  + I'm about half-way through the CDI build-time extension TCK

#### Álvaro
+ I've been mostly working on the guide for OIDC with AWS
