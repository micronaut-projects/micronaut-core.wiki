**Date:** June 8th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

### James
+ Working on changing how filters are executed to make it so that they are only executed once
  + One side effect about this change is that there will be less traces
  + Previously if a route threw an exception, th  +filter would receive the exception and then the filters would be executed again and there would be another entry with the actual response
  + I think this led to more traces than what nee  +d to be there
  + What I did was store the exception in the res  +nse as an attribute and then filters could retrieve the exception from the response
  + I also changed our tracing publisher to handl  +that
  + *Graeme*: That sounds OK to me  + Burt: You don't have to return the original r  +ponse you can return whatever you want right?
  + *James*: You get passed the request and a publisher for a response

### Graeme
+ I'm working on another part of the spec which is to at build time programmatically define beans based on other classes
  + These are called synthetic beans in the spec
+ I've been spending time with Oracle Native Function debugging

### Iván
+ On Friday the GraalVM team fixed the JNI issue that we reported
  + I tried it with the application that we were using, and it basically works
  + AWS needs to provide some GraalVM configuration for their library
  + If AWS doesn't include them, we can do it in our module and then remove them later if they add them
  + *Graeme*: Does it improve cold starts?
  + *Iván*: Using an HTTP Client in our site we saw improvements
+ I finished the Gradle and Maven plugin tasks
  + Álvaro reviewed the Maven PR and suggested some changes and I made those
  + *Iván shared the changes in the Gradle plugin with the team*
+ This morning I tried the message mapping PRs for MQTT and RabbitMQ and it still doesn't work
  + The messages are still left in the queue using the Micronaut 3 snapshot
  + *James*: That is with the version of those repositories compiled with Micronaut 2 right?
  + *Iván*: I compiled them locally but they are against 2.5
  + *Iván*: I think I will open an issue for those modules but I don't think it will work with Micronaut 3
  + *James*: Can you open an issue in one of them with a sample app and send it to me?
+ I'm having issues updating cache to switch to jakarta from javax with Micronaut 2.5
  + *James*: Since you are using the provider class, you have to have that dependency on the runtime
+ Reviewing some guides that Sergio created

### Matthew
+ I'm working on an issue related to Jackson serialization
+ *James*: I assigned you a couple of issues in GitHub related to AOP advice
  + *Matthew*: I'll take a look at those

### Denis
+ There is a big performance improvement to implementing our own flowables for routing
  + *James*: I think the thing for me that is a big concern is that whenever we want to use an operator we would have to implement it ourselves
  + *Denis*: I would only do it in filter routing
  + *James*: It could be the case the RxJava doesn't perform as well as project Reactor and when we switch to Reactor the performance will improve for that reason
  + *Denis*: Project Reactor is pretty much a fork of RxJava so I don't think so
  + *James*: So things like `onErrorResumeNext` we will need to implement ourselves
  + *James*: Have you tested this new filter code as far as performance goes?
  + *Denis*: No, not the new code
  + *James*: This should also perform better because we aren't calling filters multiple times
  + *Denis*: I feel that we shouldn't add reactive types to sequences that don't
  + *James*: I think most applications will have filters involved if they use tracing or security.  I don't think we should optimize performance for apps that don't use those things
  + *Denis*: Then we won't perform as well against all of these microbenchmarks
  + *Sergio*: I would like us to have a benchmark to test our changes against so that we know when things get better or worse
  + *Denis*: But we would need to have a dedicated machine for this as running things like this can change results from run to run based on the VM or machine running the test
  + *James*: Could we produce some kind of data that doesn't depend on the results but instead depends on the paths taken?
  + *Denis*: I think a profiler could do it, but someone might need to analyze it manually
  + *Denis*: I can provide a project to build this on
  + *James*: Can you take a look at the new filters today?
  + *Denis*: I'm having issues with my machine and I'm waiting for it to be repaired

### Sergio
+ I created the Micronaut RxJava 2 module and moved the instruments and clients until I found the default HTTP Client
  + https://github.com/micronaut-projects/micronaut-core/issues/5554
+ I have been working on guides for Secret Management and am using a JSON Web Key rotator as an example
  + https://github.com/micronaut-projects/micronaut-guides/pull/287
  + https://github.com/micronaut-projects/micronaut-guides/pull/239

### Burt
+ I'm working on the oracle function guide, it's mostly finished except for the native image issue that Graeme described.
+ I'm working on the 2nd function guide for HTTP gateway, should be quicker since there's a lot er since there's a lot of overlap
