**Date:** Apr 29th, 2021

## Attendees

+ Андрій Дмитрук
+ Graeme Rocher
+ James Kleeh
+ Iván López
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Graeme
+ Submitted a PR for producing beans from fields
  + It includes a compilation error is @Bean is used on a method that returns a primitive
  + It also makes final fields implicitly Singleton since they cannot be reassigned
  + **James**: How does prototype work in this case?
  + **Graeme**: It retrieves the field again
  + **James**: What if someone has a final field and they annotate it with @Prototype
  + **Graeme**: It would look it up every time
+ Andriy has a PR ready.  We need to determine if we want to split validation out to another library and how to handle that
  + **James**: We could create a validation-legacy module or we could move it to a separate repo and leave the existing code in an older branch
  + **Graeme**: We also don't have the Jakarta annotations supported yet
  + **James**: I think it makes sense to move to Jakarta
  + **James**: I don't think that the code compiled with Micronaut 2 is going to be compatible with code compiled for Micronaut 3
  + **James**: We won't be able to reference the javax stuff from the runtime because it won't necessarily be available at runtime
  + **James**: I think we need to try removing Javax and seeing what places need to be changed
  + **James**: In Micronaut 3 I think we can just drop support for injecting a Javax validator
  + **Graeme**: As it relates to validation stuff.  What should we do with this PR today?
  + **James**: I think we should split it off into it's own repo because we have other validation stuff to split off as well like the validation for HTTP
  + **Graeme**: Would we need to move the Artifact ID?
  + **Iván**: The hibernate validator is in io.micronaut.bean-validation
  + **Iván**: In the micronaut-hibernate module, the group is io.micronaut.bean-validation
  + **James**: I think a new repo with a legacy module with the existing code and this PR can be applied against it.
  + **James**: Then we can move the HTTP Stuff and the Hibernate validation into that repo too
+ Andriy found an issue in the compiler with nested lists of ints that needs to be resolved
  + **James**: It would be good to have a test that demonstrates this

#### James
+ I got all of the releases out
  + The thing that populates the changelog retrieves all of the changes and there were 2.5 items in the 2.4.4 release.  I had to go and manually update the changelogs
+ I'd like to release a Micronaut 3 M1 soon

#### Iván
+ Yesterday I worked on the Maven Plugin
  + Updated to allow users ability to customize docker image used to run
+ In a call this morning with AWS trying to figure out what is going on with their new AWS library because it doesn't work with GraalVM
  + GraalVM has a flag called "allow incomplete classpath" and we have that flag in Micronaut Core
  + When you have JNI configuration it fails saying that some of those classes are not there.
  + We discussed that with a member of the GraalVM team and he thought it should work
  + I'm writing a bug with a reproducer to recreate this in a standalone application
  + The hope is that for Micronaut 3 we can switch AWS support to this library instead of maintaining our own

#### Denis
+ I'm continuing with benchmarking and identifying items to improve
+ I have a few PRs
  + **Iván**: I saw a PR that was switching from the stream API to for loops.  Did that have a huge improvement that you could see
  + **Denis**: I think it is much better for optimization purposes
+ There is a performance issue when using a publisher that returns multiple things and right now we are serializing on each item at a time and there is a performance improvement if you instead serialize a list of those items once
  + **James**: I think it would be good to create a GitHub discussion around this so people that aren't on this call have an opportunity to chime in with their opinion
  + **James**: Off hand I think your suggestion makes sense
