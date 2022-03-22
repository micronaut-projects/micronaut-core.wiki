**Date:** March 22nd, 2022

## Attendees

+ Puneet Behl
+ Sergio del Amo Caballero
+ Cédric Champeau
+ Andriy Dmytruk
+ Pavol Gressa
+ Jonas Konrad
+ Dan Hollingsworth
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ John Shingler
+ Denis Stepanov
+ Tim Yates

## Agenda

+ Planning and Technical Discussion

### Planning and Technical Discussion

#### Sergio
+ I released 3.4.0 this morning

#### Tim
+ Today I've started to work on a Kotlin guide and found an issue with Maven downloading the wrapper twice on top of each other resulting in a corrupt file

#### Jonas
+ I've been working on more Jackson PRs and started on my backlog from when I was doing fuzzing
+ I cleaned up my leak detection PR.  If you could take a look at that it would be great

#### Graeme
+ Yesterday I looked into the native image failure with Kotlin and sent a PR to the Kotlin module
+ I've been working on the CDI work.  I found a bug in the CDI metadata stuff
+ I've been doing a lot of PR reviews as well

#### Andriy
+ I started adding support for the guide

#### John
+ I've been working on guides

#### Denis
+ I fixed some data and Kafka issues and fixed a new version of data with MongoDB
+ *Team discussed geospatial capabilities within Micronaut Data*

#### Álvaro
+ I've done a Maven plugin release to support AOT
+ There is a couple of loose ends that didn't make it into the 3.4 release
  + One of which is a change for the parent BOM
  + The other is a small change in starter
+ The next chunk of work I'll be doing is in the guides

#### Cédric
+ I've focused on the native build tools
  + There is a new release in progress that fixes a number of issues with Windows
  + It also fixes the issue that you found Sergio where there are problems with spaces in directories
+ I have updated the Gradle plugin and am waiting for the release of native build tools and micronaut-aot to release the plugin

#### Palo
+ I am trying to wrap up my work on the object-storage abstraction layer
  + I'm working on the tests now
