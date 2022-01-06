**Date:** January 6th, 2022

## Attendees

+ James Kleeh
+ Jonas Konrad
+ Matthew Moss
+ Jason Schindler
+ John Shingler
+ Tim Yates

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ The docs were missing for Micronaut 3.2.1 and 3.2.4
  + It looks like when we updated the build a line was deleted
  + I fixed that and rebuilt the docs
+ Made some progress with KSP
  + I think I'm almost finished with Bean Introspections

#### Matthew
+ I'm going to start looking into why we aren't outputting annotations for Java

#### John
+ Working on some guide drafts

#### Tim
+ I pushed a fix for running on M1 Macs
+ I've picked up a new card looking into getting a inheritable Nullable annotation
+ I also spotted that continuous mode doesn't work for M1 macs for Gradle because the JNA library isn't new enough
  + I got it fixed by excluding that, but I'll ping Cédric about the right way to do this

#### Jonas
+ I've done the PR for the Micronaut Serialization compatibility, but it is still failing due to some other bugs
  + James: Are the publishing modules on the list of things to look at?
  + Jonas: https://github.com/micronaut-projects/micronaut-serialization/issues/39
+ https://github.com/micronaut-projects/micronaut-core/pull/6712
