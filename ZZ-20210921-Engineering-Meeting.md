**Date:** September 21st, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Sergio
+ I reviewed the support for security context in the JAX-RS module.
  + I don't have a lot of experience with JAX-RS so I'll probably need to get some feedback
+ Also catching up on some small guide updates

#### Jonas
+ Implementing Jackson features and working on moving my API to be closer to the Jackson one

#### Iván
+ I've been looking at the redis application failure in the CI
  + I reported an issue because the application hangs up and it doesn't show any logs at all
  + I also tried with Micronaut 3.0.1 stable and it is the same behavior there
+ I've been working on OpenAPI issues and will continue on those

#### Denis
+ I was working on propagation for reactive context and I created a pull request
  + We have an issue where in POST methods we are losing the context between filters and the controller because they are different threads
  + https://github.com/micronaut-projects/micronaut-core/pull/6183
  + https://github.com/micronaut-projects/micronaut-core/pull/6187
+ I was writing some documentation examples in data and I discovered that in Groovy there are problems with using traits

#### Burt
+ I spent some time on the bug in guides where zip files don't expand correctly on Windows
  + I think the only problem is the leading slash at the root level
+ I started working on a guide for Oracle Cloud Vault
+ I'm still chipping away at the SAML security stuff

#### Cédric
+ Last week I spent most of my time working on build optimization trials
  + The goal was to generate optimized applications without requiring any changes to the user code
+ I've been spending my morning setting up Gradle build scans to get that working
  + I'll put some instructions on Gitter for everyone to do this

#### Graeme
+ I've been sending some PRs for bug fixes
  + I think I fixed the InputStream nullable thing
+ I've been working on support for repeatable qualifiers
+ I also would like to look at improving error messages in 3.1 for each-bean and each-property when there are missing beans

#### James
+ I'm working on generics within KSP
+ I plan on taking a look at the Groovy issues that Graeme submitted
+ There is a small issue with RxJava3 that needs an improvement
