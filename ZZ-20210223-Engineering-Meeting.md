**Date:** Feb 23rd, 2021

## Attendees

+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Álvaro Sánchez-Mariscal
+ Jason Schindler

## Agenda

+ Current Development Activities
+ Status of 2.4 Release
+ Open Discussion

### Current Development Activities

#### James
+ Did some bugfixing on 2.3 and the release yesterday
  + The release was successful, but there was a repo on sonatype that wasn't on central
  + **Iván**: That should be fixed now, I released a new version of the Gradle Plugin before lunch
+ The metatdata for all of the core modules is wrong.  Historically we've never done anything with that.
  + This was a mistake on their end as far as I understand
  + I checked and they have fixed it
  + This may have been a one time thing after going from the old architecture to the new
+ If you had more than one repeatable annotation, that wasn't working in Java but it worked in Groovy.
+ What is the date for 2.4?
  + **Jason**: The date I have is March 5th

#### Palo
+ I'm preparing a PR in Oracle Cloud which is support for Micrometer
+ I started on the AWS cloud starter workflow
+ My plan is to finish these items and then to start looking at the AWS module and fixing issues there

#### Iván
+ Working on the guides
  + Finished the two RabbitMQ guides
+ This morning I created a manual workflow to publish a snapshot because I needed a Micronaut Data snapshot and the build failed
  + This is happened in the past where I need a snapshot of something and can't publish the snapshot because the build is failing
  + **James**: This basically publishes a snapshot without running the tests
  + **Iván**: That is right
+ Reached out to Graeme to see if he has heard back from the GraalVM team regarding the static and dynamic images
+ Last week was the GraalVM advisory board
  + They are thinking about dropping support for Java 8 and are considering it for version 17 in september because it is a LTS version
  + Are we going to drop Java 8 support for Micronaut 3?
  + **James**: I think the current plan is to bring that up to the technical advisory board of the foundation
  + **James**: That along with a few other things like which reactive library we should use by default
  + **Iván**: Even if they do drop Java 8, we can use Java 11
  + **James**: That is going to get more complicated as more things start dropping support for Java 8.  It will make starter more and more complicated
  + **James**: If we move to Java 11 I think the bytecode that we produce will be slightly better
+ I saw this morning that GitLab is offering OSS products more minutes on the runners.  I can send the info to Jason

#### Álvaro
+ I am adding some documentation about the Maven plugin and the release process
+ I sent a PR this morning to the Terraform module which I am going to enhance with some more details

### Status of 2.4 Release

+ **Palo**: I have PR ready pending documentation for K8S client
  + **Palo**: I would have this finished but my Docker stopped working
  + **Palo**: We will need to deprecate the old Micronaut Client for Micronaut 3.0, can I deprecate that now?
  + **Álvaro**: You can deprecate it in the next minor
  + **James**: As a rule you can't deprecate anything in a patch release, it has to be in a minor or major
+ **Jason**: Eldon made the requested changes to the starter-ui.  I gave him some minor feedback, but it should be really close to releasing
+ **James**: I think I can update my items for 2.4 by March 5th
+ **Álvaro**: I am adding some documentation about the Maven plugin and the release process
+ **Álvaro**: I sent a PR this morning to the Terraform module which I am going to enhance and add some to it
+ **Álvaro**: After that I will work on the jar of jars
