**Date:** May 12th, 2022

## Attendees

+ Cédric Champeau
+ Andriy Dmytruk
+ Dan Hollingsworth
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ John Shingler
+ Dean Wette
+ Tim Yates

## Agenda

+ Planning and Technical Discussion

### Planning and Technical Discussion

#### John
+ Working on guides right now

#### Tim
+ Added the gRPC health check
+ Working on the MicroStream guide today

#### Dean
+ Continuing to work on the petstore rewrite
  + Have updated the Hibernate GORM portion to Micronaut JDBC
  + Making a number of updates in the reactive portions

#### Cédric
+ We made progress on the addition of adding support for test containers and tests in general
  + I'll write the spec in the wiki and share the release with you
+ Worked on a new release of Micronaut Build to make it compatible with the version catalog stuff that all of our projects are being moved to
+ Working on a processing issue with Micronaut Data

#### Dan
+ I added support for URI Info on the Jax-RS process
+ I also grabbed a few issues from Micronaut Core

#### Graeme
+ I have been working on GraalVM issues and trying to get the Graal test suite passing again
  + I sent a PR that feels like a hack but I'm not sure of a better way to do it
+ I have also sent a PR to fix native on MongoDB
+ I'm also working on CDI issues
+ I would like to know if we could move this meeting to Zoom as a platform
+ There are a few PRs set for review that we'll pick up when Sergio returns

#### Álvaro
+ I'm getting back to work on the Maven plugin
