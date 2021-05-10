**Date:** Apr 8th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Looking into bug on Starter Analytics where we aren't getting analytics for JDK 15 applications
+ Working with Netty folks on an issue that has come up since we upgraded Netty versions
  + They have proposed a fix that I am going to try out today
  + **Ivan**: If it works, can we wait to merge until I try it with GraalVM?
  + **James**: Assuming that it works we will need to wait for a Netty release anyway
+ Working on other bugfixes
+ I have a PR out there for InputStream support

#### Graeme
+ Working on constructor interception which is proving to be quite difficult
  + It is complicated as we have a lot of different ways that we create objects
  + I have it working for the simple case, but we have a split for Micronaut Inject and AOP and I think I have to add some AOP code into Inject in order to do this
  + **Graeme demonstrated current constructor interceptor implementation in progress**

#### Sergio
+ I am looking into this: https://github.com/aws/aws-lambda-java-libs/tree/master/aws-lambda-java-runtime-interface-client
  + We may be able to remove some of our code and pull this in, but it might not work for GraalVM
+ Released a new version of Micronaut Azure
+ Waiting for someone to review the problem-json PR.
  + They said they aren't interested in hosting the problem-json integration
+ Created a PR in starter that is ready for review: https://github.com/micronaut-projects/micronaut-starter/pull/720
+ Working on this PR from Palo: https://github.com/micronaut-projects/micronaut-aws/pull/1017

#### Denis
+ Working on integrating R2DBC
  + Created some abstractions and sharing some logic with jdbc
  + Working on some failing tests

#### Ivan
+ Reviewing some guides PRs
+ Yesterday I fixed the issue with the gradle plugin
  + I've started working on the same issue on the Maven plugin but I think on Maven we will not be able to do it automatically
  + I'll try some different cases to make sure that this works for applications with real dependencies including AWS dependencies
  + **Sergio**: Let's talk tomorrow about this because the AWS library I mentioned earlier could change this
+ Worked on Liquibase this morning due to some behavior in AWS Lambda where the migration is run more than once and the second one fails because the first one has the structures locked
  + May need to add a feature to allow people to manually run the migrations instead of running them automatically when the application starts

#### Palo
+ Created some example applications for Oracle Cloud runtimes
+ Working on fixing the GraalVM build for the Micronaut Oracle Cloud project
+ Will be working on fixing a bug in Kubernetes
