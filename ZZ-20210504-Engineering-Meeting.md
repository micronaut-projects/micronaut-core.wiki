**Date:** May 4th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Bugfixes for 2.5
+ Going to get 2.5.1 released this week
+ Hopefully will be releasing 3.0.0.M1 this week
+ Updated the starter build

#### Iván
+ Worked on the GraalVM / AWS new library
+ User reported an issue with our HTTP Client with JANSI which also uses JNI
+ I was able to find a workaround, but the GraalVM team still needs to fix the JNI stuff because it is not working w
+ Started to update the guides to Micronaut 2.5
+ Rewriting the HTTP Client guide because it was using the Bintray API as an example and that has been shut down

#### Burt
+ Started working on the guides with a Oracle Cloud deployment guide
+ I also started working on moving the HTTP Client guide off of Bintray
+ I'm going to do some more guides the remainder of this week
+ I noticed that the guide zip files the `gradlew` command isn't executable
  + **Sergio**: Sounds like an issue.  We should fix it

#### Sergio
+ I fixed the XRay integration feature and have some feedback that I'll assign back to Palo / Graeme
+ I'll be moving to guides after this morning
+ ***Sergio demonstrated the XRay integration***

#### Matthew
+ Diving into an injection issue related to iterables where it differs from the documentation.
  + I have some of it figured out and am learning the organization of the codebase
+ I'll also be doing some documentation issues here and there in bits while I go

#### Denis
+ Fix some micronaut-data bugs and released a minor version
+ Continuing on the benchmark issues
+ James: When you ran this test, did you change Micronaut core targeting JDK 11?
  + **Denis**: Yes
  + **James**: So if you changed it to JDK 8, it would probably not be very different as there isn't much that would be different, so the biggest difference would be the user's code
  + **Denis**: I was thinking we could create a API and decide at runtime which method we would use based on the version of Java
  + **James**: I think one issue there is we would have to compile the other version of it with Java 9+
  + **James**: I'm concerned about adding in bytecode that isn't compatible with JDK 8
  + **James**: From my perspective we need to understand the benefit of that in order to decide if it is worth it
  + **James**: I was thinking maybe one thing you could do is we have the JHipster benchmarks that has bean and things already set up in it, we could try to optimize for that
+ I think we should incorporate issue templates in GitHub
  + **James**: I agree, we can also link to Gitter and GitHub issues in there
