**Date:** Feb 25th, 2021

## Attendees

+ Burt Beckwith
+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler

## Agenda

+ Current Development Activities
+ Open Discussion

### Current Development Activities

#### Iván
+ Yesterday upgraded GraalVM to test Micronaut 2.4 snapshots and discovered a bug for a missing class for grpc and consul
  + I submitted a bug and it has been fixed
  + The Redis application was also failing.  I fixed it and released a new minor version of the redis module
+ Working on the guides
+ Sergio is fixing the security bug in LDAP

#### Álvaro
+ Finished remainder of documentation that I was assigned
+ Finished work on starter and maven plugin
+ Started to take a look at the jar of jars approach this morning

#### James
+ Fixed some bugs in 2.3
+ Started working on breaking changes for 3.0
  + Removal of including spotbugs
  + 3.0 isn't that far away, so I think we should start planning for our breaking changes for the release

#### Palo
+ Oracle cloud metrics has been updated and merged and Graeme is going to release a new version
+ K8S module has been updated and I will try to release it but I will probably ask for some help to make sure I do it right
+ Fixing a bug in Oracle Cloud
+ Will start investigating issues in the AWS repository
  + Please let me know if there are issues you are aware of that should be higher priority
  + **James**: I would start by validating the issues that are there and perhaps creating a branch with a failing test to start on issues

#### Burt
+ Been struggling with Graal and AWS and will reach out to Iván
+ What is the general process for creating a Graal native image of a function?
  + **Iván**: I have an application that does that you can look at
+ Planning on updating the AWS guides as I figure out what is going on
+ A couple of the modules that I am supporting have some dependency updates that need a new release
  + If I do a release in GitHub, does that push to central or do I need to do that as an explicit push afterwards?
  + **Iván**: With the changes that Álvaro did last week, it will publish it for you to central
  + **Iván**: There will be a PR to core that will fail because it will publish the new BOM but it takes a few minutes to show on central
+ Trying to finish up the blog post and guide on using JMS as part of a function.
  + I'm stuck on a permissions issue in AWS that isn't related to Micronaut

#### Graeme
+ Sent some PRs to core
  + One with the interceptor binding stuff
    + **James**: Are you done on that?
    + **Graeme**: Yeah it is ready to merge
  + We have a lot of extra overhead to support environment-specific annotation metadata, so I implemented an optimization PR that only instruments the metadata if it is needed
  + Sent in a PR to update the tracing libraries.
    + I think for Micronaut 3 we should switch to Open Telemetry as Open Tracing isn't really being worked on now
  + Working on Micronaut Data merging the events PR to get into 2.4
