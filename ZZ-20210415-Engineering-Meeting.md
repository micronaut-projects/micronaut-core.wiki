**Date:** Apr 15th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Graeme Rocher
+ James Kleeh
+ Iván López
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Graeme
+ Continuing to work on CDI implementation
+ Working on fixing some bugs
+ I sent a few PRs to Micronaut Servlet
  + They pass locally but it looks like the project build is failing

#### Sergio
+ Applying styling to guides and doing other updates
  + https://micronaut-projects.github.io/micronaut-guides-poc/latest/micronaut-email-gradle-java.html
  + I think we can start archiving the repos that we have already migrated
+ Working on AWS support
+ Reviewed PRs in Servlet

#### Denis
+ Working the R2DBC PR and trying to fix failing tests
+ Trying to profile HTTP calls for the Techempower benchmarks to investigate
  + Noticed that Vert.x is disabling leaktrace by default and getting performance improvements from that
  + Also noticed that by default we add date to response headers
  + **Graeme**: Are they not returning a date header?
  + **Denis**: I've not seen if they are or not
  + **James**: I think that is part of some RFC, but I could be wrong

#### Iván
+ Spent some time yesterday with the AWS module
  + During our call with them they pointed to a few features that could enable GraalVM support
  + It didn't work because they are using JNI and there are multiple dependencies that are not available by default
  + We let them know and will see how they respond, but at this moment we cannot use that
+ GraalVM team closed their release branch yesterday and our build failed because it is referring to a JDK version that is not publicly available yet
  + I've tried a few things in the CI
+ I made the change James suggested in Flyway to run migrations manually
+ Planning on working on the build plugins this week

#### James
+ Still working on the starter analytics issue
+ Working on a redirect bug
+ Would like to get a release of Servlet out
+ Planning on doing a 2.4.3 release.  Hopefully today
+ Trying to refactor how we handle streaming data and how we receive it
  + Currently we don't execute Filters until we execute the route and by that time we have already read part of the request which isn't good
+ Planing on doing 3.0 M1 soon
+ 2.5 release is scheduled for April 19
  + **Iván**: GraalVM is releasing on the 20th.  If we want to support the latest release could we delay the release by a couple days?
  + **James**: Yeah I think we should do that.  Should we delay a week?
  + ***Team agreed to delay 2.5 by a week***
