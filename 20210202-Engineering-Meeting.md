**Date:** Feb 2nd, 2021

## Attendees

+ Puneet Behl
+ Sergio del Amo Caballero
+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Álvaro Sánchez-Mariscal
+ Jason Schindler

## Agenda

+ Current Development Activities
+ Open Discussion

### Current Development Activities

#### Álvaro
+ Fixed a starter test
+ Reviewed some PRs from Sergio
+ Working on Micrometer
  + Going to release a new minor version.  There is support coming for New Relic Telemetry from someone on GitHub
    + **Sergio**: If we want to confirm that it is working, we can reach out to Agorapulse.  They have done some Micronaut and did the Grails New Relic plugin

#### Sergio
+ Worked on the guides migration
  + Changed the test script and updated GitHub Actions to run the tests
  + Looking for any features besides Geb that need to be added to starter
+ Looking at Swagger oauth login feature that takes generates an index.html that can handle auth for you, but if you configured the client id and client secret, they show up in the source of index.html which in many cases needs to be available to anonymous users
  + **Álvaro**: It is like that in the UI from Swagger
  + **James**: We should talk with Swagger people about this before we release
  + **Sergio**: ***Demonstrated the issue***
  + **James**: So this doesn't happen if you don't configure the properties?
  + **Sergio**: No, then it prompts you for the id and secret
  + **James**: Do we do anything in starter or anything else that configures those properties out of the box?
  + **Sergio**: No
+ Been working on security as there are a lot of issues open

#### Iván
+ Reviewed and merged a PR in the guides
+ Been looking into using the Distroless image for GraalVM and they are working
  + It needs a small dependency adjustment to work in AWS
  + Will be sending a PR to the Gradle Plugin and then later to the Maven one
+ Yesterday afternoon one of the dev advocates from GraalVM contacted me wanting to try something with AWS and GraalVM
  + He was using some of our guides which were outdated, so we had a call
  + He is going to do a blog post and may contribute to the guide

#### James
+ Released 2.3.1 yesterday
  + Added a few additional quick issue fixes first
+ There is one stack overflow error that a user reported that didn't include a sample at compilation time
+ Updating the Tech Empower app this week as I finally got that issue fixed

#### Puneet
+ Does Micronaut use Dependabot or Renovate for getting dependency upgrade PRs?
  + **Álvaro**: We actually use both Dependabot and some custom stuff using some Gradle plugins.
  + **Puneet**: Do you use Renovate?
  + **Álvaro**: No.
  + **Puneet**: Here is an example of the PR that Renovate sends: https://github.com/moltenbits/renovate-gradle-bug/pull/1
  + **Álvaro**: This looks really nice

#### Palo
+ Pushed a PR to Micronaut Oracle Cloud repository that introduces the automatic download of Oracle wallet

#### Jason
+ Met with James and Graeme on Friday to review the module maintenance list and put together an opening bid for primary / secondary assignments
  + This isn't a final list.  If you have an assignment that you don't want or didn't get one that you do want, we can trade them around
  + ***Shared the list***
  + I will publish this to the Wiki and send a link in Gitter
  + I will also set up a meeting on Friday or Monday after people have had a chance to review.
