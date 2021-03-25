**Date:** Mar 16th, 2021

## Attendees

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
+ Continuing to update the dependencies in starter
+ Tried to create a simpler example of the Jackson issue so to help them see the problem
+ There is one issue where Graeme changed the validation module to be compileOnly instead of API
  + It broke some annotation processing because other things like websocket required it

#### Palo
+ Still working on AWS
  + Creating some simple apps
  + Struggling to use the servlet filter and adapt that logic into Micronaut in an ideal way
  + I think I'll have a PR tomorrow

#### Sergio
+ Released a version of security with the GraalVM LDAP issue which adds configuration
+ Will review Palo's PR on AWS
+ Doing a course on Micronaut Security
+ James: Someone created 2 PRs in security.  I commented on one of them
  + **Sergio**: I saw that.  I think we need to do something else for that like provide a new endpoint instead of having a special role
  + **James**: It almost seems like we need a separate security rule

#### Denis
+ Working on Data
+ Discovered a bug yesterday that an internal property is not generated correctly for Groovy
  + https://github.com/micronaut-projects/micronaut-core/issues/5129
  + **James**: Is this part of bean introspections
  + **Denis**: Yes
  + **James**: If you could provide an example of the class in that issue, that would be something to go off of

#### Iván
+ I've been continuing working on the Guides
  + I've been fighting with a Kotlin guide because it was never converted to Micronaut 2
  + Will helped me with another Kotlin guide so I looked at what was being done there
+ I found a Micronaut Data bug: https://github.com/micronaut-projects/micronaut-core/issues/5129
+ Last week we agreed that we want to remove the Graal type element visitor in the plugins
  + We use the visitor ourselves in core and our modules
  + **Denis**: Can we introduce a system property to disable the type element visitor?

#### Graeme
+ I am working on CDI at the moment
+ There is one more PR James if you could look at it
  + **James**: Yeah, I can look at it today
+ *Graeme demonstrated CDI chnages*
