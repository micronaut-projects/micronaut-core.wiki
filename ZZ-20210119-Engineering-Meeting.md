**Date:** Jan 19th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Iván López
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ Dean Wette

## Agenda

+ Current Development Activities
+ Open Discussion

### Current Development Activities

#### Álvaro
+ Working with Micronaut Cache to try and release a new version
+ Working with Pavol on the Kubernetes module
  + This week there should be a new release
+ Working on a couple of PRs for Micronaut Core
  + One for Consul, and the other for the BOM checks

#### Iván
+ Working with Sergio yesterday and this morning on the Guides POC
  + We sent Jason a LOE estimate
+ Ran the GraalVM CI yesterday and found a regression on their side around H2 and JDK 11
  + Reported this to GraalVM and am waiting for a response
  + Tried a few workarounds but was unsuccessful
  + It is unlikely that this will be fixed by their release, so Micronaut projects that use H2 and JDK 11 will not work with the latest GraalVM
+ Worked on migration of Graal test applications to Gradle plugin
+ Tomorrow morning will update our projects for the latest GraalVM release

#### Sergio
+ Working on the guides POC with Iván
  + It is safe to say that we have a path forward
+ Demonstrated the POC
  + Folder per guide
  + Each guide has a metadata file that defines the features that you need to project to be generated with
  + Source code can be injected into Asciidoc guide docs.
  + We generate the code folder
    + **Álvaro**: How do you work locally with one guide?
    + **Sergio**: Current idea is to supply a system property for the guide you are working on
    + **Álvaro**: Am I able to work with the source files in an IDE?
    + **Sergio**: What you have in the repo isn't the whole project.  What you need to do is build the guide, and then open the generated project in the IDE, and then copy your modifications back into the original
    + **Álvaro**: That seems cumbersome
    + **Iván**: When you are creating a guide, you should create the sample project first just by generating a new project and then when you are done you can copy the source files into the folder for the guide and start writing your Asciidoc
    + **Burt**: I think it might come into play more later on when you are revisiting or maintaining a guide
    + **Sergio**: That is a good point but it is a chicken and an egg problem.  On one hand we want to get rid of the project skeleton because we want that to be updated for us, but that means that we have to go back and forth for the guides when updating them
    + **Álvaro**: Maybe there is something we can do in the IDE or with Gradle projects
    + **Sergio**: One issue with doing it within Gradle is that some of the guides will use Maven.  That is a good idea and is worth some thought.
+ Tomorrow will be looking at a known bug in Micronaut Security
+ Planning on revisiting the AWS module

#### Dean
+ Worked in Micronaut Core
  + Fixed some more issues with the test containers feature and starter.  Now if you select a database, you get test containers as well as the dependencies needed for your database
  + Changed the target of configuration files so that you can specify where they should go and it isn't hard coded
    + Now we can move application-test.yml to src/test/resources
  + Fixed the github workflow file for the functional tests was omitting a package
  + Pavol has some functional tests for github workflows and I think those need some configuration on CI to get those to run.  I don't know what to do with those.
    + **Álvaro**: I would ping him about that
  + Other than that everything is green and should be good
  + **Álvaro**: There was some tests that weren't being executed.  Did you check the total number of tests run to make sure they are all running?
  + **Dean**: What was happening was we split out the tests in a way that whenever we add a test to a new subpackage, we have to add the new package to the GitHub action configuration or they won't run.  We just have to remember that when we run sub packages they need to be added to the github action

#### Burt
+ The person that did the JMS PR initially merged my changes
+ The CI failed with an error code 137 which google says is due to it running out of memory
  + It works successfully locally
  + Here is the failure: `https://github.com/micronaut-projects/micronaut-jms/pull/1/checks?check_run_id=1727319352`
+ Have a few more documentation updates but assuming I get past the failure above, this should be ready for 2.3
