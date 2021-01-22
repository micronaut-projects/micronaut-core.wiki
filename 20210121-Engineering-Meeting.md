**Date:** Jan 21st, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Palo Gressa
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ Dean Wette

## Agenda

+ Current Development Activities
+ Open Discussion

### Current Development Activities

#### James
+ Investigating several Netty-related battles
+ Reviewing and merging PRs
+ In this meeting would like to get a consensus on if we are a go for 2.3
+ I'll schedule meetings with the group to discuss the Jakarta annotation updates and planning for 2.4

#### Iván
+ Submitted PRs to a few modules and updated core and starter for GraalVM
  + The issue with H2 and JDK 11 with our Gradle plugin is still happening
    + Without the gradle plugin it works, but with it, it fails
    + **James**: We probably shouldn't halt the release for this
    + **Graeme**: It also works for Java 8 and it is an existing bug.  It was an issue in 2.2 as well
    + **Graeme**: I'm working with the GraalVM team on this as it seems to be related to var handles
+ Released a new version of Micronaut SQL with Álvaro's help as it was stuck in SonarType again
+ Working now on updating remaining test applications to the new Gradle plugin
+ I think we can release 2.3
+ A few folks have asked about the timing of the 2.3 release on Gitter because GraalVM 21 is not compatible with Micronaut 2.2, but it will work in 2.3

#### Palo
+ Almost finished with the guide that integrate Micronaut Functions with SQL
  + Working on integrating some code that automates the process of retrieving some credentials for the connection to Oracle database in Oracle cloud
    + **Graeme**: Oracle cloud procedure to connect to a database includes supplying a wallet file as part of your application and it needs to be someplace accessible.
    + **Graeme**: You don't want to put it in the docker container as that would be a security risk
    + **Graeme**: We are trying to simplify it so that when Micronaut starts up it makes a REST call to retrieve the wallet and then holds it in memory.

#### Graeme
+ Updates to the Gradle plugin and released a new version
+ Added some more functionality to the immutable copy constructor in 2.3
+ Fixed some other bugs
+ Latest version of the Micronaut VSCode extension has been released
  + ***Demonstrated Micronaut VSCode Extension***
    + Micronaut extension currently limited to creation of new projects
    + Next release will include auto-completion of available properties
    + A number of other features coming in the future

#### Burt
+ Resolved the GraalVM failure he was experiencing
  + Memory failures were due to multiple images being built at the same time
+ Having difficulties releasing to Maven Central
+ Fixed some bugs in the BOM PR
+ I think we're good on JMS for the 2.3 release
  + Documentation still needs some work
  + **James**: Is there a feature in starter for JMS?
  + **Burt**: No, I'll take a look at doing that this morning
  + **James**: I'd be happy to give you an introduction to how things work or perhaps someone else can help out
  + **Dean**: I can help out with this as well
+ Started looking at Pulsar and am looking forward to getting started on that

#### Dean
+ Finished up some changes for the Mongo starter feature
+ Looking at this bug: https://github.com/micronaut-projects/micronaut-starter/issues/619
  + It seems that the preview controller and the diff controller are returning different things for the same error, and I think there is a bug there
  + For this issue adding a feature validator would fix this, but I think generally we need to make the preview and diff controllers consistent with how they handle the errors
+ **James**: Did you see the changes I made for the configuration stuff in starter?
  + **Dean**: Yes. I was fixing a specific issue and it looks like you did some more general design changes

#### Álvaro
+ I've been having issues with Maven Central
+ Was finally able to release the Maven Plugin, but there are other releases in the queue.
+ Need updated releases for Kubernetes, Cache, and Discovery Client
  + I'll try to do those releases after this meeting
+ Sergio said that he wants to do another security release
+ I think tomorrow is the best time for the 2.3 release
  + **James**: I can start the release today and finish it tomorrow.  The release isn't final until Starter is released

#### Jason
+ I wanted to poll the team and ask how you would feel about us publishing expected dates for future releases.  What do you think?
  + **James**: The dates might change and if the do that would change future dates, so if we do it I would prefer it to be easily editable
  + **Álvaro**: We should limit it to the next minor and next major as we may not always do a minor release
  + **James**: It hasn't happened yet, but we may not have enough features to do a minor release, or if we are approaching a major release our time might be better spent preparing for that.
  + **Burt**: If we had to delay a week due to lining up with a GraalVM release, we may not want to wait the full six weeks for the next release
  + **Jason**: Thanks that is good feedback.  I'll circle back with the team on this
