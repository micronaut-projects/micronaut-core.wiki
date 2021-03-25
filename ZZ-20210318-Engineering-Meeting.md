**Date:** Mar 18th, 2021

## Attendees

+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities
+ Issue Review

### Current Development Activities

#### Graeme
+ I would like to come to a consensus on removing some behavior in Micronaut 2 for Micronaut 3
  + **Graeme demonstrated issues injecting a bean that extends Provider always returns a null**
  + Issue is that when you have a Provider that provides a type, you can implicitly inject the type
  + One option is to create a Factory when a Provider is created that produces the type of the provider and then allow people to inject the Provider directly
  + Another option is to remove this behavior
  + **James**: Removing it makes sense to me.  If people want it to work this way, they can create a Factory instead of using a Provider
  + *Group agreed*
+ Working on CDI updates

#### Iván
+ Yesterday tried to update the k8s client to the latest Micronaut version and received a compilation error
  + Reported in Gitter
+ Fixed a few things in the GraalVM stuff
+ We have an application that is testing a library with an Introspected bean and an application that uses the bean in a controller
  + Last week, this test started to fail saying tha the class in the library is not found
  + **James**: There was recently a change the the bean introspection module regarding Jackson.  I doubt it would cause this, but you could try it before that commit
  + **Iván**: I will try that

#### James
+ I've been working on fixing the bean introspection module for some cases in Jackson
  + I think I have it figure out
+ I fixed a couple of issues in starter
+ I would like to release 2.4.1 today.  I think we have most of the major issues figured out

#### Denis
+ I'm working on Data.  I created a PR for entity mapper
  + **Graeme**: Denis is underselling the great work he has done on Micronaut Data.  He recently added support for immutable types in Micronaut JDBC and hopefully soon in R2DBC

#### Palo
+ On tuesday I continued with xray and I want to have it finished by the end of the week
+ Yesterday I worked on a redis issue where when a health indicator is failing it leaks connections to other health indicators

#### Jason
+ New website is now live

### Issue Review

+ https://github.com/micronaut-projects/micronaut-core/issues/5099
  + **James**: What would make this difficult is the property source loaders do not know which environments have been passed
  + **Graeme**: I think there is a way to pass that
  + **James**: It depends which method is called.  There is a load method and a loadEnv method
  + **Iván**: I think that defining things in different files is good enough.  This seems like it will add a lot of complications
  + **Graeme**: I think there are higher priorities elsewhere
  + **Iván**: What about properties that aren't yaml?
  + **Graeme**: This would be a yaml specific thing
  + **Palo**: I think this request is pretty new.  We should wait a bit before saying we won't do it to see if there is more demand
  + **Graeme**: I agree with that
  + **James**: In general, this is one of those things that impacts startup time.
  + **Graeme**: There a few things that Spring does in its configuration that I think we should consider.
  + **Graeme**: For example, if a property fails to load it throws an exception with the location of that property
  + **Graeme**: Also, it would be nice to have the ability to mount configuration maps inside the first line of your application
  + *Group decided to leave the issue open to see if it gets more support*
