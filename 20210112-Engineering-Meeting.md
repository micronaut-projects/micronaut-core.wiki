**Date:** Jan 12th, 2021

## Attendees

+ Burt Beckwith
+ Iván López
+ James Kleeh
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ Dean Wette

## Agenda

+ Current Development Activities
+ Open Discussion

### Current Development Activities

#### Álvaro
+ Working on joint project for the build plugins
  + Realized that we will need to do joint releases as well.
  + Will likely need to bump the major release for both at the same time
  + Tried to use the build plugins we have in the modules, but doesn't think we will be able to use them due to conflicting task names
  + Would like to have a chat with Graeme to discuss

#### James
+ Found that the diff tool doesn't take in the java version selected from the UI
  + Put in a PR to fix that
+ Started to take a look at supporting the Jakarta annotations
  + Issue right now is that there is `javax.inject` in the byte code of a lot of things
  + If we were to switch right now to Jakarta, it would not be compatible with any code that was compiled prior
  + Graeme felt we should continue to use `javax.inject` internally but support both
  + Was able to satisfy most of the Jakarta TCK by mapping the Jakarta annotations except "providers"
  + The idea is that for Micronaut 3 we will no longer use `javax.inject` and instead use Jakarta
  + Will set up a separate meeting with everyone to suggest 3 possible paths forward
+ Took another look at the pipelining issue for the TechEmpower benchmarks but hit a roadblock
+ Released 2.2.3 which included a number of bug fixes
  + One of which was the implementation of "follow redirect" on our client

#### Dean
+ Have a few PRs.  One for test containers and the other for a bug
  + Right now, if you select a database, it will automatically include the test container dependency, but it does not include the configuration unless you select the test container feature
  + For some databases, like Mongo, there is no special TC URL available
  + Suggest that we automatically add test containers when selecting a database
  + ***Álvaro***: I think they should be dependent
  + ***Dean***: If you select one of the SQL features, it adds test containers to the feature set, but that doesn't work for the configuration
  + ***James***: I think this is a bug.
+ Taking a look at [Starter Issue 588](https://github.com/micronaut-projects/micronaut-starter/issues/588) - Looking if we should make the test container `testRuntimeOnly` or `testImplementation`.
  + For Mongo, it has to be test implementation because you have to have access to the API
  + ***James***: There is a test in starter that is running MariaDB with test containers that I believe is working correctly
+ Should we update to Gradle 6.8?
  + ***James***: Yes, I think we should for 2.3
  + ***Dean***: OK, I'll do that in starter

#### Burt
+ Getting really close to a releasable JMS
  + Currently working on documentation for all 3 languages
  + I think for 2.3 it will probably be a milestone instead of a 1.0
  + I could use some help with releasing the module
  + Currently, it should be pretty comparable to other messaging implementations

#### Ivan
+ Merged a few PRs and did some releases
  + This morning while releasing views, it got stuck with sonatype, I could use some assistance debugging that
+ Been working on an issue with GraalVM that is currently not working on the release branch
  + This seems to be an issue with GraalVM.  Would like to talk to Graeme to see if he can talk to the GraalVM team
+ Going to finish up basic support for banners
