**Date:** November 30th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Iván
+ Updated the test suite to use the new version of our gradle plugin and discovered a few issues

#### Graeme
+ Continuing on the build time serialization and is almost done

#### James
+ I have been reviewing PRs and fixing bugs for a 3.2.1 release later this week after which I'll spend more time on KSP

#### Jonas
+ I've been going through a number of Micronaut projects trying to make them compatible with the serialization updates
  + Most of the time it is fairly straight forward

#### Sergio
+ I saw the draft PR for email and reached out to them to incorporate their changes in my work for micronaut-email

#### Denis
+ I'm working on some Kafka issues
  + I tried to implement the transactions that we wanted to have but I hit some issues with timeouts and I think it might be related to test containers that may not have transactions configured
+ I'm also prototyping some Mongo integrations and found some bugs and some improvements that we can make

#### Cédric
+ 0.9.8 GraalVM Gradle plugin has been released that will address some issues that we were having with the Micronaut plugin
+ *Team discussed continuing to automatically applying the GraalVM plugin*

#### Palo
+ I have finished the implementation of the K8S operator but I have some unreliable tests that I'm working fixing
+ I am now writing a oracle cloud function that connects to an oracle database in oracle cloud and I've been hitting strange issues using native image and that is what I'm working on now
+ I would like to ask everyone to provide some comments to the object storage abstraction layer design so that I can work on it during upcoming Christmas breaks

#### Jason
+ Submitting some documentation around how major changes are merged into the framework to the BOD for approval.
  + Both James and Graeme have already reviewed the document.
  + Presuming it gets approved I'll share more about the details of that document and we'll post is someplace public.
