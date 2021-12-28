**Date:** October 19th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities
+ Declarative Client Does Not Fire Bean Created Event

### Current Development Activities

#### James
+ Spent a lot of time fixing issues assigned to 3.1.1 and released 3.1.1 yesterday
+ I think I'll do 3.1.2 on Monday
+ I just saw that you solved the issue with HttpClient.create Jonas
  + There was another issue that Sergio created regarding HttpClient.create and Jackson
  + *Sergio*: I don't think that is related
  + https://github.com/micronaut-projects/micronaut-core/issues/6324
  + *Jonas*: I think it might be related
+ There is an issue that I would like to get the groups feedback on
  + When you send a request, apparently you aren't supposed to send more than one cookie header
    + There are two methods where you add cookies to a request and each will add multiple headers if you call it more than once
    + *Team agreed that adding cookies should append cookies to a single header*

#### Sergio
+ I've been working on the Paseto implementation
  + https://github.com/micronaut-projects/micronaut-security/pull/813
  + There is a working example in that PR, but right now it is a breaking change because there are a number of classes in the jwt module that are needed for both
+ I also published a Micronaut Functions guide

#### Jonas
+ I'm working on sending server pushes over HTTP 2 which is challenging because we are using an adapter to go from HTTP 2 to HTTP 1
  + *Graeme*: I believe in the Netty examples, they had a tiles example where they sent multiple files
    + https://github.com/netty/netty/tree/4.1/example/src/main/java/io/netty/example/http2/tiles

#### Burt
+ I'm working on the X509 stuff and it is going well and I think I'll have a PR this week

#### Graeme
+ I am looking at bug reports around custom scopes
+ I've also been having fun with Palo and Kubernetes and other cloud integrations
+ I'm also working on the build-time JSON stuff that Jonas started
  + Jonas did a lot of work to decouple Jackson, but I think there may be some more that we need to do

#### Cédric
+ Most of my time has been spent on the Micronaut Build Modules
  + I have been meeting weekly with Gradle and have discussed some of the problems I am facing
    + One of the issues is that there is an annotation processor crash that is transparent and you don't know that all of your classes have been generated
+ I've been working on the AOT module and need to introduce a new pattern that can extract an application context build without running the application.
  + There needs to be an entry point for the optimizer to capture the application context
  + One idea I have is to have something like a application context customiser that you would implement if you want to modify the application context before the application starts
+ I will need to release a new release of the Micronaut Gradle module and want to release some documentation there
  + The issue is that the Micronaut Gradle is not a module so it doesn't have the documentation additions that modules have

#### Palo
+ I'm fixing some bugs in our Micronaut SQL module around UPC
  + It seems we are not starting our pools in the expected way so added that and a number of other issues arose from that

#### Denis
+ I'm still working on the Criteria API.  It isn't ready yet but it is getting further
+ I've also fixed some bugs in Micronaut Data

### Declarative Client Does Not Fire Bean Created Event
+ *James*: There is an issue reported where when people create declarative clients, it isn't registered as a bean and does not fire a bean created event
  + I'd like opinions from the group on the right way to do this
  + *Graeme*: We could fire that event in that case
  + *James*: The issue with that is we would need to create a bean definition and a bean id
  + *James*: I was thinking we should probably create an API specifically for this
  + *Graeme*: Yeah, I think that might be the best way forward
