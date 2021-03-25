**Date:** Mar 11th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities
+ Issue Review

### Current Development Activities

#### Graeme
+ Working on the CDI related stuff now that 2.4 is out
+ I sent some PRs already which are probably in good shape to review
  + https://github.com/micronaut-projects/micronaut-core/pull/5075
  + One of them is for qualifying by annotation member
  + Introduces a new non-binding annotation

#### Sergio
+ I have been working on Security and AWS.  I'm going to try to go through my modules
+ I would like to try to add Maven plugin support to starter

#### Iván
+ I have continued migrating the guides
+ I created the Geb feature in the guides and Sergio merged it
+ Now I'm working on one that creates and uploads an Excel file
  + For this guide we need the feature that Sergio mentioned being able to inject Gradle and Maven plugins because it needs the Chrome driver
  + We will need to do the same for Maven.  I did a quick look and saw a Maven plugin for downloading the binaries
  + I've submitted a rough PR of that guide with the things I could do
+ Writing a blog post about the new guides infrastructure and as part of that will ask the community for help in reviewing the guides
+ I saw a few days ago that the Netty team released a new version so I tried to upgrade micronaut-core but there were a few test failures

#### Palo
+ I fixed some AWS issues and no I'm looking at adding AWS xray tracing module as it had the most likes
  + I expect it will take me a couple of days

#### Burt
+ Working on native image with Pulsar
  + They have a strange thing where they have shade libraries that are shading other libraries
  + I think I'm down to the last few things
  + **James**: Is there for Pulsar an issue created somewhere so that they know this is a problem
  + **Burt**: I should do that.  It is definitely in their interest to do that

#### Denis
+ I was working on the data project so I'm fixing a number of issues there
+ Current PR adds fixes for join tables and join columns in JDBC
+ I would like to take a look at the reflection warning that is only in Maven and not in Gradle
  + **Iván**: Yeah I don't know if that is because of our Maven plugin or if Maven just complains about more things
  + **Denis**: I thought it would be in Gradle too, but I wasn't able to see it

#### James
+ Released 2.4
  + It took me all day to do the release.
  + The issue was that the new Coherence stuff was explicitly trying to use the "${" as the version in Gradle
  + There was also some issues that were added as part of the feature but was still left in the build file
  + One dependency was being added multiple times
+ It seems like we have broken something with Jackson with wrappers and lists when we fixed some other bugs
  + I fixed the bug on our side, but now I think there is a bug in Jackson
  + I'm going to create an issue with Jackson and use any information I get from that to figure out what I should do

#### Jason
+ New website will be released a week from today

### Issue Review

The team reviewed the following issues.  Updates available in the issues:

+ https://github.com/micronaut-projects/micronaut-core/issues/4981
+ https://github.com/micronaut-projects/micronaut-core/issues/4004
+ https://github.com/micronaut-projects/micronaut-core/issues/3685
+ https://github.com/micronaut-projects/micronaut-core/issues/3064
+ https://github.com/micronaut-projects/micronaut-core/issues/2616

