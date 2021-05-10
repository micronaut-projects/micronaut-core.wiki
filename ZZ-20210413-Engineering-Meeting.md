**Date:** Apr 13th, 2021

## Attendees

+ Андрій Дмитрук
+ Burt Beckwith
+ Sergio del Amo Caballero
+ Pavol Gressa
+ Graeme Rocher
+ James Kleeh
+ Iván López
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Wrapping up the Netty upgrade
  + Working through HTTP 2 SSL issue with the vert.x client
+ Updated Micronaut Servlet project to use the new error response processor
  + Also updated it to 2.4
+ Would like to start working on the reactive upgrade for Micronaut 3

#### Sergio
+ Working on reviewing the new AWS library to see if we can use it in our module
  + https://github.com/micronaut-projects/micronaut-aws/issues/1024
  + Stuck on GraalVM initialization because the new thing uses JNI
  + We always have incomplete classpaths and it errors out
+ Iván reviewed the problem PR this morning
+ Released elasticsearch module
+ Released security module
+ Working on the styling of the guide

#### Iván
+ Received PRs in each module to upgrade to Gradle 7 and they all failed
+ Yesterday I tried to upgrade our build plugin to Gradle 7 and then the Gradle http plugin we use failed.
  + They have since fixed it but that failed as well
  + I also noticed that the folks from Micrometer tried to upgrade and it failed for them as well
  + I opened an issue and once that is fixed I will resume working on upgrading the plugin
+ This morning I've been working on the guides to add the metadata information and putting it in a JSON index
+ Plan is to work on the AWS item that Sergio mentioned and if we can make it work we can remvoe the custom thing we have
+ I submitted the PR for the Liquibase changes.  It is ready for you to review James

#### Graeme
+ Working on interception of constructors
  + I have it working now and I'm working on documentation
  + There is one thing that seems like it might be a breaking change
    + For proxies where proxyTarget is set to true we only invoke post-construct hooks on the target bean not on the proxy
    + However on preDestroy hooks we invoke on the proxy and on the target bean
    + **James**: That seems broken because the pre-destroy would be called on the proxy multiple times
    + **Graeme**: I don't think it would work because the preDestroy call on the proxy wouldn't make it to the target
    + **James**: This issue seems familiar.  I think I remember someone reporting something about preDestroy and request scope a while back
  + Hopefully I'll have this done this week
+ I met with an intern of ours earlier today
  + He submitted a draft PR for validation
    + It needs some documentation, but he has a whole lot of tests

#### Denis
+ Have almost finished the PR for R2DBC updates
  + Experiencing some issues with some of the drivers but need to spend some time investigating it

#### Palo
+ Last week I finished the server-hosted runners in Oracle Cloud and general builds in Micronaut k8s builds are passing
+ Yesterday I started on a Redis issue where the health check endpoint gets stuck

#### Andriy
+ I was working on changing the default validator so that it supports generic parameters
  + https://github.com/micronaut-projects/micronaut-core/pull/5240
  + **James**: If you are making changes I think you should make sure that it fits the Bean Validation 2.0 spec because that is an update for Micronaut 3
  + **James**: Do they have a tck Graeme?
  + **Graeme**: They probably do
  + **Sergio**: Here is the spec: https://beanvalidation.org/2.0/spec/
  + **Sergio**: The TCK: https://beanvalidation.org/2.0/tck/
  + **James**: It looks like the test code itself is using a library to do the validation.  Perhaps we could use JUnit and that library to do the tests
  + **Graeme**: Possibly.  There is also a number of things that we don't support
