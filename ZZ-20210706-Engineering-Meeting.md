**Date:** July 6th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Pavol Gressa
+ James Kleeh
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler

## Agenda

+ Current Development Activities

### Current Development Activities

#### Graeme
+ Been working on module upgrades
  + Been fixing some bugs as I find them
+ Sent a PR last week for bean import
  + It is passing the JSR-330 spec
  + Groovy doesn't have a good way to scan packages, so it doesn't support this
    + *James*: Does Paul know that?
    + *Graeme*: I don't know if he does
    + *James*: Can you send me a messages that states what the issue is so I can convey that to Paul?
    + *Graeme*: Yes, I'll do that
+ We don't need to update all modules to Micronaut 3
  + Some modules just need the jakarta and reactor changes
  + PR was done for the GCP module
+ Some modules don't need micronaut-reactor
+ Denis has worked on a PR improving the metadata format and I provided some feedback on that PR
+ Cédric is working on something that will record licenses of 3rd party transitive dependencies for a module
+ There is no place that we have written down our release policy / cadence.  Does anyone object to us writing that down?
  + *James*: I'm not opposed to that as long as it is clear that those aren't strict timelines and circumstances can change them
  + *Graeme*: I recorded it here: https://github.com/micronaut-projects/micronaut-core/wiki/Release-Schedule

#### Sergio
+ Will be creating a PR for the Reactor updates
  + https://github.com/micronaut-projects/micronaut-core/tree/rxjava2-reactor-with-reactor-andrxjava2
  + If a user wants to make a controller that uses Reactor, they will still need to add Micronaut Reactor
  + If they want to use RxJava2, they will need to use a new Micronaut RxJava2 module which will be the ideal upgrade path
  + There is a new registry for HTTP Clients because there wasn't a common interface before
+ Want to investigate why some guides are failing with 3.0.x

#### Burt
+ Working on the Kafka guide and will do Oracle streaming guide based on that
  + *Sergio*: It would be good if the Kafka guide is equivalent to the existing RabbitMQ guide
+ Added a "copy to clipboard" button to the guides
+ Worked on support for Rocker templates to the Maven Properties guide

#### Matthew
+ Fixed some issues for the upgrade of Servlet and that is now ready to go
+ *James*: There is currently an issue with redirects timing out that seems to be related to the messages having a body
+ *James*: I think we need to review the way that filters are executed in Servlet to see if they are consistent with how they are in Netty

#### James
+ Fixed some minor issues and did a merge of 2.5.x into 3.0.x which caused 3.0.x build to start failing
+ This week I'd like to get a milestone release of Micronaut 3 with the reactor change and I'll also release 2.5.8
  + *Graeme*: Can you try to get the bean import PR in?
  + *James*: yes
+ I'll also be working on updating some modules this week
