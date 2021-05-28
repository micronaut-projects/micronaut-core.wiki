**Date:** May 25th, 2021

## Attendees
+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Pavol Gressa
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Iván
+ Working on GraphQL
  + Moved the examples to the docs examples
  + Wrote a GraphQL guide and assigned the PR to Sergio
  + Fixed an issue with GraphQL and GraalVM
  + Was testing GraphQL with Micronaut 3 and found some failures dealing with the Jakarta change
    + **James**: The Jakarta change isn't complete yet in Micronaut 3
    + **Iván**: Once the conversion is complete, would we expect it to work?
    + **James**: No, you'll need to update the dependencies and the code to work with Jakarta
    + **Iván**: So if I want to make any module compatible with Micronaut 3, I'll need to make a branch to add the Jakarta dependencies and the project reactor dependencies, and use Micronaut 2.5 in the module because Micronaut 3 isn't released yet
    + **James**: Yes.  I think that is what I'll have to do

#### Sergio
+ I have the AWS training this week and I won't be able to attend the next engineering meeting
+ Yesterday I was testing the release of GraalVM docker native image to the AWS elastic beanstalk
+ Yesterday I was fixing some issues with Azure functions
+ I also have a PR from Denis for the data module
+ I asked for some reviews in the Secrets Manager PR.  I flagged a few features as experimental but they seem to work

#### Denis
+ I was working with some GraalVM problems with Kafka.
+ I have started to work on documentation for data
+ I would like to change some of the ways that we store information in annotations in Data
  + **James**: If you change it, be sure to let people know that code compiled with the old version won't work anymore

#### Matthew
+ I've been working on some failing tests when using Micronaut Security in servlet engine

#### Palo
+ I filed some issues in the Maven Plugin related to some GraalVM issues that I had
  + **James**: If you are aware of some gaps in the Maven plugin, please file issues
  + **James**: There were some known limitations of the Maven side so you might be in one of those gaps
  + **Palo**: I think we should at least improve the documentation.  The Gradle plugin documentation is just the GitHub readme and the Maven one is a different structure
  + **James**: The Gradle plugin docs definitely need to be improved.  The Maven documentation was done that way because it matches the documentation that other Maven plugins do
+ I think we should discuss how the Maven and Gradle plugins work and what is shared between them
+ I'm going to do a release of Micronaut Kubernetes with some community contributions

#### James
+ My goal this week is to get 3.0.0.M1 released
  + **Iván**: Are we waiting for something to make this happen
  + **James**: No.  Other things just keep coming up
