**Date:** July 8th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ James Kleeh
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Sergio
+ I got some feedback on my reactive PR and am working through those
+ I added some changes to the reactor, RxJava2, and RxJava3 modules
+ I'll be looking into some filters in the guides after these changes

#### Burt
+ Working on the Kafka guide
+ After this I will be working on the cloud streaming guide

#### Cédric
+ Continued working on updating the Micronaut build plugins to use the updated GraalVM plugin

#### James
+ Was working on upgrading the Kotlin module and ran into a number of issues
  + The big one is that the module does not use Javadoc
+ Also upgrading the RabbitMQ module
+ Discovered an issue in the way that we shut down
+ I'd like to do a 2.5.8 release today for a memory leak issue
+ Once the RxJava stuff gets merged in, we can do another milestone release

#### Denis
+ *Graeme*: Can you update Micronaut Data for 2.5.8?  There are a few fixes that would be good to include
  + *Denis*: Yes
  + *James*: Just let me know when you do the release
+ Spent some time fixing r2dbc integration in Micronaut Data
  + It looks like some of the drivers behave strangely when you convert to a Mono
+ I will be working on the metadata PR and then it should be ready for merging
+ I was also looking at some GitHub Actions JUnit reports that shows the results of the tests nicely
  + *James*: We used to have something like that and it was causing issues
  + *Graeme*: That was because GitHub actions got stricter about permissions and anyone who contributed a PR that isn't on the team would fail due to them not having the permissions

#### Matthew
+ I did some minor adds to my Micronaut Servlet pull request and moved the PR from draft to review
+ I'm also working through the once-per-request filter logic for Servlet
+ Tomorrow afternoon I'll be out and I'll be on vacation all of next week

#### Graeme
+ I've been fixing bugs in core
+ There are a few bugs as well that I would like to get the fixes in for Micronaut 3
  + One of which is the removal of ASM scanning.  It has been replaced by introspections and adds a lot of classes to native image that are not-needed
  + I also think we should stop re-packaging caffeine
  + Longer-term I think we should split the classes that we use for injection into a separate module so that they aren't on the runtime
+ I've been working on an upgrade for Micronaut SQL
