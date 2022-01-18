**Date:** January 18th, 2022

## Attendees

+ Cédric Champeau
+ Andriy Dmytruk
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ John Shingler
+ Denis Stepanov
+ Tim Yates

## Agenda

+ Current Development Activities
+ OpenAPI Server Generation Demo

### Current Development Activities

#### James
+ Bean generation stuff with KSP

#### John
+ I'm working on guides

#### Tim
+ I've been looking at trace events for new handlers
+ I looked at if you had a functional client that returned void that threw a NPE and did a PR for that
+ I'm looking at path templating
+ There is also another issues about SSL config between client and server

#### Andriy
+ I think I'm finished with the OpenAPI generator for server and will create a PR this week
+ I can do a demo later if there is time

#### Iván
+ I've submitted a few PRs to the OpenAPI module
+ I've submitted two PRs to core to fix
+ Today the GraalVM team releases the new version and tomorrow I'll submit a PR to core to update our dependency

#### Jonas
+ I've been working on my bugfix backlog
+ There has been an interesting issue with Security that I'm looking into involving annotation mappers and enum values

#### Burt
+ I have a few questions about the tracing module
  + Since we are keeping the old stuff and the new stuff, should bugs we are fixing in the module also be moved to core
  + *James*: In general, no

#### Álvaro
+ My initial focus will be with the Maven plugin

#### Cédric
+ I'm working on integrating Micronaut AOT into Maven
  + I managed to make it work for the simplest JIT mode, but it doesn't work with fat jars or native image yet

#### Graeme
+ I've been looking at a CVE report that someone reached out to me about
  + I sent a PR for it but I'm not really sure how to test it if you could take a look James
+ I'm writing a blog post for the serialization updates

#### Denis
+ I fixed some issues in Micronaut Data
+ I was looking at this GraalVM problems because I can't merge PRs without the GraalVM builds passing
  + *Team discussed what is occurring in the native tests*
+ I have been looking at the ways that properties are refreshed and how to improve it
  + *Graeme*: I'll take a look at the PR and provide you some feedback on it

#### Matthew
+ I am finishing up an issue with an annotation on a field with a corresponding setter, which should be done today for Java

#### Jason
+ As I shared in December, some official documentation regarding major changes to the framework has been going through the Micronaut Foundation Board of Directors
+ The BOD has approved the language.  I'm going to add the document to the Wiki and will share the link with all of you to review
+ I'll review the document in a bit more detail on Thursday with the team after you've had a chance to review it

### OpenAPI Server Generation Demo
+ *Andriy demoed his OpenAPI server generation updates to the team*

