**Date:** April 7th, 2022

## Attendees

+ Sergio del Amo Caballero
+ Jonas Konrad
+ Dan Hollingsworth
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ Dean Wette
+ Tim Yates

## Agenda

+ Planning and Technical Discussion

### Planning and Technical Discussion

#### Dean
+ Working on the `@Blocking` documentation issue
  + There is a little snippet of the docs in the guides that needs to be updated for Micronaut 3
+ There was a report for Micronaut Spring that I was able to duplicate but if I re-write the test as a JUnit test, it passes
  + It has to do with the Application Runner Listener and I need to look a bit deeper into that
  + *Sergio*: If you have an example that works with JUnit, push it to a repo and share that with the user
  + *Dean*: I can do that

#### Tim
+ I got the Mongo Micronaut Data guides in review and will be spending the rest of the day looking at the dependencies
  + Currently, it looks like the launch feature installs the sync dependency
  + *Team discussed the dependencies required for Micronaut Data MongoDB and how it should be supplied to new apps through starter*
+ I'm also working on the turbo-native app towards getting that working

#### Dan
+ Working on the AWS Lambda event serialization
  + There is a problem when we serialize maps with lists of strings for some reason that results in an illegal state exception
  + I had to create some of the JSON for the tests by hand.  There were not good examples in the documentation or their repos

#### Álvaro
+ I merged a pull request in starter to close the gap between maven and gradle with Micronaut AOT
  + Cédric and I will be creating a common repo for shared code
