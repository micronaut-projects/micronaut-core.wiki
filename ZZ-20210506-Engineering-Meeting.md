**Date:** May 6th, 2021

## Attendees

+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Iván
+ Having difficulty in the micronaut guides CI due to a env variable that was overriding a micronaut property
+ Updated guides that were using the Bintray API as an example
+ Having difficulty working with the Rocker templates
  + **James**: We don't have to be locked to Rocker correct?
  + **Sergio**: No, we aren't locked to Rocker
  + **Iván**: In starter Rocker is being used with Gradle 7 so perhaps I am doing something wrong
+ GraalVM fixed that bug that was stopping us from using JDK 16.
  + Built our basic application in JDK 16 with GraalVM and that all works now

#### Sergio
+ Migrating all of the AWS guides
+ When you have the gradle application plugin it configures itself so that the shadow plugin will build a fat jar
+ For Maven, we were not applying the Micronaut Maven Plugin
+ I fixed the issue that Zak was having on the multi-tenancy guide and published the guide
+ We have to update the master branches of every repo to use Gradle 7 because of changes to the documentation step
  + https://github.com/micronaut-projects/micronaut-starter/pull/770/files
  + I will do the changes to my repos in the next week
  + **Iván**: I'll do the same in my modules

#### Matthew
+ I'm finishing up the iterable injection issue.  I should have a PR later today
+ Then I will look into some documentation bugs or if there is another issue that you think would be good to start with
  + **James**: Just let me know and I'll get a few things prepared for you

#### Denis
+ I'm continuing the benchmarking work.  I'm about to create some PRs for core.
+ Can someone merge 2.5 into 3 in core?
  + **James**: Yeah, I'll do that

### ExecuteOn Discussion
+ **James**: I think right now if you have execute on set to IO it will also execute the filters on IO
+ **James**: I think that for some updates in 2.5 I will need to always execute filters on the event loop
+ **Jason**: If you asked me where filters were executed I would have guessed that they are always on the event loop because they pre-date the controller
+ **James**: Same here.
+ **Sergio**: I can see the benefits of executing on the same thread pool as the controller method
+ **James**: The issue is that for us to execute the filter on IO we would have to context switch multiple times to pull data from the request
+ **Denis**: Is there an issue of view rendering being forced onto the event loop
+ **James**: You can still pass that off to another executor pool
+ **Iván**: I always thought that they were executed on the event loop and as a rule tried to never block in a filter
+ ***James shared his screen to illustrate the situation***
