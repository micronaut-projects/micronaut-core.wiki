**Date:** June 29th, 2021

## Attendees

+ Burt Beckwith
+ Cédric Champeau
+ Pavol Gressa
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities
+ Issues with MockBean

### Current Development Activities

#### Graeme
+ Working on CDI
+ Annotation inheritence stuff has gone in and needs to be tested across the modules
+ Will start participating in module updates soon
+ I think it is unlikely that we will be ready by the end of July

#### Iván
+ I've reviewed and merged the nats PR upgrade for Micronaut 3.0
  + *Graeme*: Are we releasing modules that depend on Micronaut 3?
  + *Iván*: Yes.  Micronaut 3 Milestone 2.  Some modules depend on each other and there will need to be a version that they can use to complete the upgrade
  + *Graeme*: I think what we've done in the past is release Micronaut Core disabling the BOM checks and then we've released the modules afterwards
+ I've also been working in the graphql module which doesn't depend on anything and it fails with javax Inject not found
  + I don't know if this is a bug that needs to be reported
  + *Graeme*: That sounds like a bug
+ Burt submitted a PR to the guides which fixed a few things
+ I think we have changed something in Micronaut 2.5.6
  + In the guides there are test failures that come up due to timeouts with the HTTP client
  + Locally it works, but on CI it fails
  + I'm going to try to reproduce this with 2.5.6

#### Palo
+ Last week I tried to use AWS secret manager but unfortunately it is not in a state that can be used for us
  + I created an issue in the AWS module and discussed with Sergio how we could make it work
+ Starting updating the Micronaut Test module but it depends on Micronaut SQL which depends back on Micronuat Test
  + *Graeme*: I'm going to take a look at the SQL module
  + *Graeme*: I think we should do a milestone release of Micronaut 3 after the reactive stuff is in there that doesn't include anything further

#### Denis
+ There are a lot of changes and it is difficult for me to maintain this PR
  + *Graeme*: I think we need to take a look at the PR and decide what it is that we want to do with it
  + *Graeme*: If there is going to be a new metadata format I think we need to think about what we would want in that format
+ I'm looking at improvements for class generation
  + https://github.com/micronaut-projects/micronaut-core/pull/5672

#### Cédric
+ On the topic of releasing milestones, I'm pretty sure we can do something better with composite builds to test releases without having to release artifacts
+ I've been working on the GraalVM Gradle Plugin and the Micronaut plugin
  + I'm also writing tests

#### Burt
+ I'm finishing up the cloud API Gateway guide and hitting some snags
  + One of them is that I need 2.5.7 because of some updates I did to the Oracle Cloud module
  + I sent a message on Gitter yesterday about a weird Kotlin error I've been getting
    + It works when it is deployed, but it doesn't work in CI
    + *Iván*: Are you writing kotests or JUnit tests for the guide?
    + *Burt*: I'm using JUnit
    + *Burt*: I may check to see if it works with Kotlin 1.5
    + *Graeme*: I don't think we should invest more time in this
    + *Iván*: You can also disable the tests for the Kotlin portion of the guide and explain in the guide about the bug in CI that is causing issues
  + I should have this guide out today

#### Matthew
+ I am mostly done with the upgrade to Micronaut 3 for Servlet.
  + I have a few tests still failing
  + I need to finish up a documentation task and then I'll get another

### Issues with MockBean
+ Palo: I opened a bug for MockBean in Micronaut 3
  + https://github.com/micronaut-projects/micronaut-core/issues/5669
  + *Graeme*: We can add a special case for MockBean that disables the compilation error in this case
  + *Graeme*: Or we document the change and force people not to do it this way
  + *Cédric*: I just checked and when Spock mocks classes with contructor args, it just injects null as args
  + *Graeme*: That is another option.
  + *Graeme*: Another option is to use un-safe, but that is likely to be taken away in a future JDK version
  + *Cédric*: Could we do some recursive mocking?  So the arguments become mocks themselves?
  + *Graeme*: Perhaps
  + *Graeme*: The other option is we change the way that MockBean works but it would still need to be able to use swap out the beans
  + *Palo*: What if we provide an annotation to disable these checks and use that with MockBean and then if other people want to continue to use this they could
  + *Graeme*: My vote goes toward compiler warning and documentation.  Any other thoughts?
  + *Graeme*: I will update the issue
