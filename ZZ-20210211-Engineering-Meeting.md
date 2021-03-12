**Date:** Feb 11th, 2021

## Attendees

+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler

## Agenda

+ Current Development Activities
+ Removal of Spot Bugs Dependency
+ Open Discussion

### Current Development Activities

#### Graeme
+ Have been working on changes for 2.4.x
  + Reduce the number of dependencies needed to use Micronaut DI
  + Removing the spot bugs Nullable annotation
  + Introduced a new module called Micronaut Context
+ Switching back soon to starting on CDI alignment
+ I have been nominated as a CDI committer
+ Met last week with the Project Manager of Kotlin at JetBrains
  + They are increasing focus on server-side Kotlin and they want help Micronaut users have a good experience
  + They are assigning someone to focus on Kapt
  + If we have issues with Kapt, we can reach out to them for some help
+ Received an interesting email from Johnathon Ellis who is the CTO of DataStacks (behind Cassandra)
  + They want to build an official Micronaut integration

#### Iván
+ I have been working on the Maven plugin to add the same GraalVM things that I added to the Gradle plugin
+ In the gradle plugin we create mostly static native images now with the plugin, and Álvaro suggests that we shouldn't do that and we should continue creating dynamic linked native images
+ I'd like to know what you all think because I may have to change things in the Gradle Plugin
+ We had to change the our images to be static
  + **Álvaro**: When you generate a GraalVM native image by default it is dynamic and we don't know the implications of generating mostly static images
  + **Iván**: Dynamic images with GraalVM work.  There are some issues with static images where some types of things aren't working
  + **Álvaro**: I think it should be an option to allow some users to use it, but I don't think we should default it
  + **Iván**: So if we don't do static linking, it won't work with the Alpine image
  + **Álvaro**: The problem was ours in that we were using the latest tag in the docker image which is a bad practice
  + **James**: So is the solution to tag it to the latest version that works?
  + **Iván**: We can go back to the version of Alpine that was working
+ As we published 2.4 snapshot with a new name, a lot of things are broken

#### Álvaro
+ I am trying to get a new release of Micrometer out.
  + The existing configurer is relying on setting the composite registry
  + In theory the way the interface is designed, you can configure your own registry
  + However everywhere else it is reliant on the composite registry
    + **James**: If the issue is that the composite meter registry isn't meeting our needs we can fork it and change it
    + **Álvaro**: There is no composite configurer by default

#### Sergio
+ I finished a big OpenAPI documentation update PR to clarify things
  + I think once we merge we should do a release to make the docs live
+ I have also made some PRs into core

### Removal of SpotBugs
+ **James**: I want to have a conversation about the removal of SpotBugs around if it should be removed in 3 or 2.4
+ **Graeme**: I think that I would like to get it into 2.4 and a way to ease the upgrade challenge would be to update the build plugins to include it
+ **James**: I don't really like the idea of changing the build plugins for that
+ **Graeme**: I also want to point out that we tried to remove it in a previous release but it was still being pulled in transitively
+ **Sergio**: In the starter we were using Javax Immutable annotation and that is no longer available
+ **Sergio**: If we consider the licensing issue as a bug, then we can fix it
+ **James**: Semantic versioning doesn't care if a breaking change is due to a bug fix or not
+ **Álvaro**: It has to be fixed in a backwards-compatible way
+ **James**: Is the license issue with SpotBugs or FindBugs?
+ **Graeme**: Both.
+ **Iván**: There are also issues with GraalVM as well
+ **Graeme**: I'm not opposed to leaving it as it is and waiting until Micronaut 3.  That just means people will use it incorrectly for longer
+ **Graeme**: I do think we should go through the effort of changing our own code so that we aren't using it
+ **Álvaro**: It is not possible to add this as a compile-only dependency from the Maven plugin.  The only way to do it would be through the parent POM
+ **James**: What are the correct options for users today?  What should we be recommending?  We should say to use our annotations or JetBrains or something else?
+ **Graeme**: Yes
+ **James**: What about the Immutable annotation that Sergio brought up?
+ **Graeme**: I think that is a documentation annotation
+ **Graeme**: What about this:  For 2.4 we add spotbugs back as a dependency but we output a warning each time it is used and say that it will be removed in a future version
+ **James**: If we did that then users that want to exclude it from the build in 2.4 could do so and that gives them a path forward
+ **Sergio**: I think Graeme's idea is a good idea.
