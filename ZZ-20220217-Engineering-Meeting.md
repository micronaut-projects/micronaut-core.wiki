**Date:** February 17th, 2022

## Attendees

+ Cédric Champeau
+ Andriy Dmytruk
+ James Kleeh
+ Jonas Konrad
+ Nemanja Mikic
+ Matthew Moss
+ Jason Schindler
+ John Shingler
+ Tim Yates

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Continued on with KSP and the lack of default value support there continues to be a problem
  + It doesn't seem like they are interested in fixing it, so we may have to submit a PR for that

#### Andriy
+ I'm working on the OpenAPI client guide and hope to have that done next week

#### Jonas
+ I finished the PR with all the leak fixes for 3.4
+ I also added a PR to 3.3 to make leak detection a bit more reliable
+ I also looked at the HTTP Pipeline refactor thing and I made a separate PR just for the refactoring part not for the multi-plexing

#### Tim
+ This morning I worked on that PR for 4.0 where we handle date and date formats better

#### John
+ Working on more guides

#### Matthew
+ I've gotten a few of my PRs cleaned up
+ I'm starting to look at the ordering of shutdown of execution processor and scheduled methods
  + When is the close method on these objects called?
  + James: When the context shuts down

#### Cédric
+ I have finished a new release of the Gradle plugin and worked with with Álvaro on some things
