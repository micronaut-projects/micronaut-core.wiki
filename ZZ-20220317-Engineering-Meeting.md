**Date:** March 17th, 2022

## Attendees

+ Sergio del Amo Caballero
+ Andriy Dmytruk
+ Pavol Gressa
+ Jonas Konrad
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ John Shingler
+ Tim Yates

## Agenda

+ Planning and Technical Discussion

### Planning and Technical Discussion

#### 3.4 Release
+ *Sergio*: My plan is to release 3.4 on Monday and continue doing testing today and tomorrow and release on Monday unless we find anything blocking
+ *Sergio*: I found an issue with GraalVM native image that we should resolve first

#### Guide Test Updates
+ *Tim*: The running on the individual tests for the guides used to be an independent action, but now they run together.  The first run took a long time but subsequent runs only took 9 minutes because it was able to use the cache

#### Jonas
+ I got approval to contribute to Jackson and I'm catching up on some PRs that I want to make there

#### Tim
+ I got all of the guides running
+ There is a static analysis failure in the Kotlin module that I need to look into
+ There are a few bugs I'm looking into

#### Andriy
+ I've done some changes to the OpenAPI generator
+ Sergio, can you take a look at the client guide?
  + *Sergio*: Yes

#### Palo
+ I want to wrap up my work on the object storage stuff by the end of this month

#### Álvaro
+ I'm wrapping up the integration with the Maven plugin

#### Graeme
+ I'm still working on adding support for reflection to executable methods
  + I'm targeting Micronaut 3.5 on that
+ I'm also working on CDI

