**Date:** June 10th, 2021

## Attendees

+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler

## Agenda

+ Current Development Activities

### Current Development Activities

### James
+ I've been working on a bunch of fixes for Micronaut 2 around streaming and incorrect 200 responses
  + *Sergio*: I'm working in RxJava in core right now, so that might cause some conflicts
+ There are a few items in Starter that I want to resolve before releasing M2
  + I'll also be putting together a blogpost for this
+ I would like to release a 2.5.6 early next week
+ Iván: What happened with the RabbitMQ stuff that you tried the other day?
  + *James*: I sent a PR to RabbitMQ for that and tried it with your application and it worked
  + *Ivan*: OK, I'll try that on my machine with MQTT and we can do a new release for Micronaut 3
+ I ran across an issue with starter and GraalVM
  + An issue was created a while back to show binary files on the preview pane and Eldon submitted a PR that was merged to fix it, but it doesn't work
  + I was looking into it and I ran it locally with Java and it works but when I run it with GraalVM it doesn't
  + *Iván*: I saw an issue yesterday about the JUnit name that was misspelled and Eldon included a test that works in Java but fails with GraalVM
  + *Iván*: I'll take a look at both of these tomorrow

### Sergio
+ In core I commented out the RxJava dependency and am working on getting things to compile again without it
  + Many of the files are tests, but there are a number of other places as well
  + Once this is done, I'm going to work with James on what to do with the default HTTP Client
+ In the documentation, we have some ASCII doc macros.  I've created a Reactor one and have a PR ready
+ I've made a change in the guides so that in a new PR for the guides the only tests that runs are the ones for the guide that you changed
  + https://github.com/micronaut-projects/micronaut-guides/blob/master/build.gradle#L109-L128

### Graeme
+ I've been working on the bean builder stuff
  + It isn't quite finished yet, but I have something almost working for Java
  + *Graeme demonstrated current state*

### Iván
+ Released a new version of the grpc module as it was broken
+ I worked on the TypeElementVisitor issue and I submitted a PR to core
  + *James*: We are waiting for Cédric to look at that first correct?
  + *Ivan*: Yes
  + *Graeme*: I'm also wanting the native image folks to take a look at this
+ I also started removing the tie with @Introspected and GraalVM
  + Once we fix the Enum bug, I'll fix the code and we'll be able to merge that
