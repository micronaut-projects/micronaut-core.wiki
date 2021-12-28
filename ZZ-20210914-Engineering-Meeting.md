**Date:** September 14th, 2021

## Attendees

+ Cédric Champeau
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Jonas
+ Submitted a PR for the bug I found on Friday
+ I talked to Graeme and Denis yesterday about how we might use the JSON generator features for Micronaut Data.  Especially for document databases

#### Iván
+ A new version of Netty was released yesterday and I tried to include it and discovered that their BOM is broken
  + They have fixed that issue so hopefully at their next re
+ The JDK 17 CI test that is failing is due to the runner we are running only having one CPU
  + I can recreate this locally by setting a docker image to run with one CPU
  + Something has changed in JDK 17 because in older JDKs it works
+ I'm going to try the PR that Cédric submitted
+ *Team discussed the switch to the new GraalVM plugin and if it constitutes a breaking change*
  + *Team discussed lack of current documentation for Gradle plugin*

#### Sergio
+ I've been working on modules
  + I released a version of Micronaut Views today
  + I have been working through updates of Micronaut Security
    + *Team discussed options for allowing access to routes without attaching an authorized user to the request*

#### Denis
+ Yesterday I was talking with Jonas and Graeme about the serialization tool to use in the data project
+ I am looking at support for Kotlin co-routines in data
+ I also discovered that we don't support the Kotlin flow types in data

#### Cédric
+ I just started the kick-off of the Gradle enterprise trial
  + If you want to join the slack channel, let me know
  + We can start as soon as we have the DNS set up
  + We will be starting with the Micronaut Core build
    + *James*: Can you move to Micronaut Starter next?
    + *Cédric*: Yes.  That is a good one to work on
+ Iván discovered a bug with the BOM upgrades that I fixed but Graeme found another one this morning that looks similar
  + *Iván*: I also discovered another one this morning
  + *Iván*: If we release a new version of a module
+ I've also been working on build-time optimizations for GraalVM and Micronaut
  + Looking to reduce the image size and make the builds faster

#### James
+ I found that we have a good amount of tests that aren't being run in the HTTP Client module because they are using JUnit 4
  + I went through those and upgraded them to JUnit 5 and luckily they were still passing
+ Someone reported an issue about the management endpoints
  + When the datasource is down we report the URL in the output which can sometimes include parameterized input
    + I have a PR to fix this
+ I started to review Jonas's PR
+ I also reviewed other PRs from Graeme and others
+ *Jonas*: Can we merge 3.0 into 3.1?
  + *James*: Sure
+ 3.1 should be ready by the end of the month.  Due to vacations we didn't really take an opportunity to do our normal planning exercise.  We will resume that for 3.2
