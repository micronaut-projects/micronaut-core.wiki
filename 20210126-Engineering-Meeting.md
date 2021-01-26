**Date:** Jan 26th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ Dean Wette

## Agenda

+ Current Development Activities
+ Review of "Under Consideration" issues
+ Open Discussion

### Current Development Activities

#### Dean
+ Added on to Burt's JMS feature in starter by adding commands for creating Consumer and Producer classes
+ Working on issue getting bogus error messages with combination of Oracle DB and R2DBC
+ Looking at the stability issues in the Starter CI
  + There is a retry step available in the GitHub marketplace that we can consider using
  + Most of these tests are failing due to some kind of connection failure
  + **James**: There is a Retry annotation for Spock that we could use
  + **Álvaro**: Also, there is a retry Gradle plugin as well

#### Álvaro
+ Have been looking into OpenAPI issues there are quite a few and more seem to be coming every day
  + **James**: I initially was looking at OpenAPI.
  + **James**: We were unable to use Swagger itself because it relies on reflection
  + **James**: What we did was try to re-implement their code for our use instead of trying to work with them to move their code to a compile-time event
  + **James**: That means there are likely a number of issues as we probably don't support all the cases they do.  Also, when their code changes we don't necessarily know about it
  + **Álvaro**: There are a lot of people that use OpenAPI, and I think we made the right choice to build it the way we did
  + **Jason**: I think it would still be worth approaching them to see if they have considered moving away from reflection
  + **James**: Long-term that is probably better for them.  It would also benefit other frameworks
+ Looking into an issue with the gradle plugin

#### Iván
+ Finished the upgrade of the GraalVM test applications to use the Gradle Plugin
+ The gradle plugin automatically pulls down the latest version of Graal when it creates a container and I'm unable to use the version of Graal that I am testing
  + I think we should update the gradle plugin somehow to allow us to override that
  + **Álvaro**: You can provide your own instructions to Docker and in there copy your version of Graal over the one that was downloaded.  It is hacky but it would be easier to maintain
+ I re-ran our Graal CI and there are a few things that aren't working.
  + I've created an issue with the Graal team and pinged Graeme in Gitter
+ Working on the Guides with Sergio tomorrow morning

#### Burt
+ Started working on Apache Camel integration
  + Haven't used it before, so I might have to spin up on it
  + **James**: Is this Apache Camel?
  + **Burt**: Yes.  At its core, it is a messaging thing.  Graeme asked me to look into this next
+ Need to go back to JMS and improve the error handling.  There are some places where the errors are being swallowed that we need to expose
+ **James**: Where is Pulsar at on your priorities?
  + **Burt**: That is in there as well

#### James
+ Released 2.3 last week
+ Working on some core issues
+ Working on the tech empower tests to get them working with Micronaut 2

### Review of "Under Consideration" issues

+ https://github.com/micronaut-projects/micronaut-core/issues/3289
  + **Álvaro**: I don't think users are writing many factories, so this might be a feature more for us than for them
  + **James**: I think that this is something that people would just expect to work
  + **Burt**: I agree.  I would be frustrated if I was trying to do this and it didn't work
  + ***Team agreed this should be taken on***
