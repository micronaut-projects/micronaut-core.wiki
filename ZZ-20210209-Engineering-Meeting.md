**Date:** Feb 9th, 2021

## Attendees

+ Eldon Ahrold
+ Burt Beckwith
+ James Kleeh
+ Iván López
+ Álvaro Sánchez-Mariscal
+ Jason Schindler

## Agenda

+ Current Development Activities
+ Demo of Starter UI Updates
+ Open Discussion

### Current Development Activities

#### Iván
+ Worked on GraalVM tasks that were pending
+ Upgraded the GraalVM test applications to use the latest gradle plugin version
+ There was an issue I reported a few weeks ago using HTTPS that has been fixed
+ This morning I updated the Netty version
+ Working on testing the guides with the latest snapshot
+ **James**: What is the status of the LDAP issue?
  + **Iván**: Sergio is going to try to fix the bug.  He assigned the bug to himself.

#### Burt
+ Yesterday I asked a question on Gitter about taking over some of the module maintenance
  + Cache, Flyway, Groovy, Hibernate Validator, JMX, Liquibase, MongoDB, Neo4J, RabbitMQ, RSS, Spring
  + Is anyone opposed to me taking over primary maintainer on these?
  + **Iván**: I would like to keep primary in both Flyway and Liquibase
  + **James**: For RabbitMQ you can put me as the secondary
+ Working on the Pulsar feature and just sent a PR
  + The big thing that is left is the documentation and samples
  + Sent a message to the person that did the original PR
+ Went through the Micronaut Core docs this weekend and am planning on sending a number of PRs for code sample cleanup and language updates
+ I want to work on a guide for JMS and probably a blog post
  + Planning on doing a function that sends JMS messages in multiple cloud environments
+ Switching back to Camel this week

#### Álvaro
+ Working on migrating the build plugins to the new sonatype infrastructure
+ Trying to remove all usages of Bintray where possible
+ The idea is we would publish snapshots to oss.sonatype and releases will go to Maven Central
  + **James**: That is where our snapshots used to go and we moved away from it because we had a number of issues
  + **Álvaro**: We have access to the new infrastructure and it is really fast
  + **Álvaro**: The URLs are different but most of the rest of the process is the same
  + **Álvaro**: We may have some issues with the build plugins themselves as we'll need to publish them in central
  + **James**: Do all of our accounts that had access to the old one have access to the new one?
  + **Álvaro**: I'm not sure.  You may need to send me your username
+ Testing the new Nexus publishing plugin which is should be released today or tomorrow
  + Will probably need to do a release with `-TEST` suffix to test the process

#### James
+ This week I'm starting on supporting the Jakarta annotations for 2.4
+ Also will be working on bugfixes and other issues
+ Ever since we updated to JUnit 5 in core, the inject-tck tests are no longer running
  + The tcks are JUnit 4 test suites, and I don't know how to get those to run in JUnit 5
  + **Álvaro**: I think you need to bring in the `vintage` module to run JUnit 4 tests

#### Eldon
+ Have been working on some Micronaut UI features that were in the backlog
  + Keyboard shortcuts
  + CLI instructions
  + Link Sharing
  + Linking to specific files in preview mode
  + *Demonstrated new Launch Features*

#### Jason
+ I want to make sure everyone is aware of the JFrog Bintray timeline
  + https://jfrog.com/blog/into-the-sunset-bintray-jcenter-gocenter-and-chartcenter/
  + Bintray will be shutdown on May 1st including the API
  + JCenter will no longer accept package submissions after March 31st
  + JCenter will continue to serve artifacts until February 2022
