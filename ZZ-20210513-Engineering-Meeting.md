**Date:** May 13th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Denis Stepanov

## Agenda

+ Current Development Activities
+ Open Discussion

### Current Development Activities

#### Graeme
+ Continuing CDI support
+ Fixing generic type injection support, submitted PR
+ Changed behavior around resolving singletons and exposed bean type. Only the exposed bean type should be resolvable
+ PR for default Named ready for review
+ We should remove micronaut-examples

#### Burt
+ Working on guides with Oracle Cloud

#### Ivan
+ Updated GraalVM test suite to jdk 16

#### Matt
+ Working on issue with Principal argument binding in Undertow

#### Denis
+ Working on Micronaut Data bugs
+ Profiling the server
+ Needs PR reviewed for performance

#### Sergio
+ Working on AWS secret manager integration

### Open Discussion

+ Discussed improvements to guides page, making it wider and fixing resources link
+ Discussed kotlin jdk16 support with starter. To implement workaround or not. Will determine if the fix can be made to work out of the box with Maven and if so we will implement it, otherwise we will disable the support
