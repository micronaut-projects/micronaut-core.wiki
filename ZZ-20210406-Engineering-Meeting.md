**Date:** Apr 6th, 2021

## Attendees

+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Iván
+ Worked with Sergio because last week Will tried to migrate some AWS guides and there were some problems
+ Opened an issue for the gradle/maven plugins
  + https://github.com/micronaut-projects/micronaut-gradle-plugin/issues/171
+ Opened a number of issues for starter
+ Someone stated on Twitter that Kotlin was broken for GraalVM
  + Found an issue had already been reported
  + Did a PR and Sergio merged it
+ Yesterday someone from AWS contacted us to talk about AWS support.  I will talk with him and Sergio and update the group here
+ Sergio submitted a PR to support adding Gradle and Maven plugins as part of starter.  James, it would be good if you could take a look at this
  + https://github.com/micronaut-projects/micronaut-starter/pull/720
  + **James**: Yeah, I'll take a look

#### Denis
+ Working on integration with r2dbc in data
  + There is some functionality missing on cascading and other improvements there
  + Trying to share more code between r2dbc and jdbc

#### James
+ Looking into the servlet module fixing some thing there
+ Releasing a new version that depends on Micronaut 2.4
+ Looking into what is required to get more versions on the starter UI and get that going
+ Need to make sure that the website doesn't list milestone or RC releases as the latest release
+ Working on a memory leak that applies to file uploads
  + Currently, we subscribe to the request body before we apply filters
  + I think that we shouldn't even start reading the body until the filters are complete
+ They released snapshot rounds on the techempower site
  + There are areas where Quarkus is performing much better than Micronaut
  + I think we should look into that
  + **Graeme**: In general, the HTTP layer of Micronaut has some deficiencies
  + **Graeme**: One thing I know they are doing differently is they are using vert.x and in vert.x there are multiple event loops
  + **Denis**: I can take a look at this when I'm done with Data
  + **Graeme**: In general, we haven't spent much time optimizing the HTTP layer and it is probably about time for us to do that

#### Palo
+ Finished the xray PR and it is available for review
+ Prepared a PR that configures keystores for AWS
+ Hitting memory and CPU limits for kubernetes using self-hosted runners and now I want to test creation of the runners on demand
  + I would like to finish this this week
  + **Iván**: I read something in the past about how it could be dangerous to use self-hosted runners for GitHub actions because PRs could run almost anything on the runners
  + **Palo**: I think there are some things you can do to make sure that the runners are only used if the branch is under the Micronaut organization
+ I need to finish some guide work that I've been working on

#### Graeme
+ Trying to get Windows GitHub action CI tests running for both the Gradle and Maven plugins
  + One of the problems might not be solvable as it doesn't seem that we can build Linux containers on Windows in GitHub actions
+ There are a few bugs for the Gradle plugin on Windows that I'm looking at as well
+ We have a Netty upgrade PR that I haven't had time to look at but it is blocked by some file upload stuff.
  + This is related to a CVE in Netty so we should probably upgrade
  + **James**: I'll take a look at that
+ Working on constructor interception for AOP and post-construct and pre-destroy interception
+ I sent a PR to fix some Kotlin compile warnings.  This would be good to go into 2.4.3
+ Gradle 7 is at RC2 phase right now.  Gradle 6 is broken on Java 16 right now.
  + Gradle 7 seems to work, but we need to do some more testing to make sure everything works as expected
  + **James**: If it is out in two weeks, we can add it to 2.5
  + **Iván**: If we add it to starter we can see if there are failures there
  + **James**: Do you want to give that a try Iván?
  + **Iván**: Yes, I will do that
