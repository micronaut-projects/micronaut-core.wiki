**Date:** July 22nd, 2021

## Attendees

+ Sergio del Amo Caballero
+ Andriy Dmytruk
+ James Kleeh
* Jonas Konrad
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities
+ Remaining Micronaut 3 Items

### Current Development Activities

#### James
+ Have been upgrading modules
+ Did another release of Micronaut Groovy
+ Sergio, is the AWS issue with functions fixed?
  + *Sergio*: It is not fixed
  + *James*: I'll take a look at that today
  + *Sergio*: There is a PR there with a test failing
+ Also released MQTT and RabbitMQ
+ Next step is to figure out what is blocking starter.
+ Hopefully early next week we can get a release out that works with starter

#### Sergio
+ I have released Security, RxJava2, Views, Reactor, RxJava3, and a number of other modules
+ Azure should be ready soon

#### Iván
+ I have been releasing a few modules and working on the GraalVM apps
+ I have been looking at issues with GraalVM CI errors
+ I released a patch release of Micronaut Spring
+ I reviewed Burt's PR around the Kafka stuff
+ *Team talked about module updates required to not use Reactor*

#### Graeme
+ I have been trying to get Micronaut Servlet done because it is blocking a release of other modules
+ I am trying to assist the Coherence people work on a Micronaut 3 upgrade
+ Have been reviewing Jonas's and Andriy's projects

#### Denis
+ Trying to update Data, but there are some issues with Hibernate that I'm trying to understand
+ I'm also hitting some Kotlin issues in CI
  + *Graeme*: That is usually because the dependencies have more than one Kotlin version.  If you look at the dependency graph for the sub-project, you will probably see more than one Kotlin
  + *Graeme*: In Micronaut Servlet I had a similar issue and I did this: https://github.com/micronaut-projects/micronaut-servlet/blob/master/test-kotlin-jetty/build.gradle#L6-L14

#### Jonas
+ Working on JSON Streaming Prototype
  + https://github.com/yawkat/mn-prototype-json-gen

#### Andriy
+ Working on the format for the query values for the client as well as multipart requests

### Remaining Micronaut 3 items
+ Some remaining modules
  + Cassandra
  + Redis
+ More upgrade documentation is needed
+ RC Release July 26th,
+ GA Release Week Of August 9th
