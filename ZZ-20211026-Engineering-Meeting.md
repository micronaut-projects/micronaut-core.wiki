**Date:** October 26th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Jonas
+ I've been fixing general HTTP bugs
+ A few hours ago I pull requested some PR for the cross-channel exception
  + The build is timing out and I think that might be my fault

#### Matthew
+ Continuing to work on the AWS route executor.  That is almost done
  + This involves a bit of a behavior change for exception handlers that aren't also annotated with "Status"

#### Denis
+ I'm finishing the Criteria API.
  + I'm writing some documentation today

#### Iván
+ I've been working on the OpenAPI stuff
  + I submitted a PR yesterday but both James and Graeme put some thoughts there that I will need to adjust
+ I've been working on the Maven Plugin upgrade
  + When I upgraded to the latest one on Micronaut Core, the GraalVM CI started to fail for Maven applications because of the plugin
  + Cédric and I worked on that
  + Now the build is only failing on CI on Windows and I'm looking into that
  + Once this is done, I need to submit a PR to core to update the plugin
  + This will be a breaking change because the coordinates for the plugin is different and we will need to change the parent POM
  + *Team discussed nature of this change and ways to make it smooth for users*

#### Sergio
+ I'm working on a bugfix in the security module where we are aggressively caching all JWKs keys that are configured and it is causing performance issues

#### Cédric
+ I've been fixing from BOM issues in the 3.x line
+ I've also fixed some issues with the Gradle plugin and native image
+ I am also working on documentation for the 3.0 branch with the idea that we would document how to migrate with the 3.0 version

#### James
+ I've been reviewing PRs
+ I'm currently working through an issue where the creation of a fresh app with a certain set of features won't run
  + It is a combination of Flyway and the Discovery Client
  + There is a circular logic that is causing an event to fire
  + I'm looking at ways to solve this issue
+ I spent some time debugging KSP to find the cause of my bug and I figured out the issue with that and they said they are going to fix it

#### Graeme
+ I've been working on the bean serialization stuff
  + I have it largely working
  + I'm working on implementing it using Bean Introspections
  + I've found some other issues with Bean Introspections that I need to fix and send PRs for
    + There is no way to control the visibility of the methods that you want to be included or excluded
    + For example, you may want to only include public fields
  + There is also a lot of rules in the Jackson annotations to be picked up at build-time and validated at build-time
    + Date and Number formatters, name conflict detection during unwrapping
+ https://github.com/micronaut-projects/micronaut-core/pull/6410
