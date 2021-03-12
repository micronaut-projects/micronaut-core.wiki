**Date:** Feb 4th, 2021

## Attendees

+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Álvaro Sánchez-Mariscal

## Agenda

+ Current Development Activities
+ Open Discussion

### Current Development Activities

#### Iván
+ Updating gradle plugin for GraalVM
+ Working on bug fixes in gradle plugin
  + Will bring up findings in the future to make decisions about changes
+ Found bug in LDAP blocking progress for GraalVM
  + Sergio will look into this

#### Sergio
+ Guides
+ Starter PR related to guides to allow features to apply dependencies
  + Discussed different approaches to the goal
  + James said it has to be done via the apply method
+ Will do a POC of storing versions in a pom.xml so dependabot can update the versions

#### Álvaro
+ Build plugin published that uses resolved versions
+ Working on Micrometer, having issues with the library
  + Will do Micrometer release tomorrow

### Open Discussion

#### Bintray Changes
+ Álvaro suggested moving to GitHub packages for build plugins

#### Group ID Change
+ Discussed some modules are using io.micronaut.configuration where the group id was changed.
+ Need to change the package for GraalVM
