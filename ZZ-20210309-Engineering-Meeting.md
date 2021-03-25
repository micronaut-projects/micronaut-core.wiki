**Date:** Mar 9th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Pavol Gressa
+ Iván López
+ Jason Schindler

## Agenda

+ Current Development Activities

### Current Development Activities

#### Sergio
+ Working on checking the error format changes to see if we can introduce problem json
  + James merged some of my suggestions
  + We should be able to use this within JHiptster integration
  + James mentioned that we may want to reach out to Zolando to see if they are interested in maintaining Micronaut integration
+ James merged some of my changes into starter
+ Going to focus the rest of the week in my modules

#### Palo
+ Have been fixing some AWS issues and requested reviews from Graeme and Sergio
+ Going to be continuing researching AWS issues with Medium labels
+ Memory issue in AWS Lambda we are going to look at later because the amount that memory increments aren't large
+ Managed to merge the coherence bom and release the coherence first milestone module
+ Made a number of starter changes for coherence and am awaiting review on that

#### Iván
+ I've been working on the guides, but while doing that I've discovered a few issues with annotation processors for Groovy and Maven projects
  + Submitted a PR for fixing that in starter and it is merged
+ I fixed an issue for the Gr
+ I fixed another compilation issue in Micronaut Data that Graeme has fixed in 2.4 and James will cherry pick in 2.3
+ Now that we have the fixes that Sergio contributed to starter, I can work on more of the guides
  + I'm able to work on the guides that require Geb
+ Will continue on the guides and hopefully there are no issues there
+ We are waiting on 2.4 for a PR in starter to get merged

#### Burt
+ I've been working on the Pulsar module
+ The person that worked on it initially got it pretty far, but I've hit some snags
  + I hit a GraalVM issue with the Pulsar client where a library that they use is causing problems because it is using unsafe
  + **Iván**: What I've done in the past with unsafe is use the Java native agent
+ I had been working on the AWS blog post for using JMS in a function
+ I fixed some bugs in Kafka and I did a release of that
+ **Iván**: Is Kafka working with GraalVM?
  + **Burt**: Yeah
  + **Iván**: Something we can do is create a test application for Kafka.  Then I can help you configure everything in our CI
  + **Burt**: Thats a good idea
