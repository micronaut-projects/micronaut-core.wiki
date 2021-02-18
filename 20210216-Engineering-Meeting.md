**Date:** Feb 16th, 2021

## Attendees

+ Burt Beckwith
+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler

## Agenda

+ Current Development Activities
+ Open Discussion

### Current Development Activities

#### James
+ Working on 2.3.x bugfixes
+ Graeme merged support for Jakarta Inject updates
  + Javax inject annotations is in all the bytecode
  + The idea is to always look for javax
  + Users can use jakarta annotations and we map them to javax
  + **Iván**: So even for 3.0 we will support javax?
  + **James**: We will support it, but it won't come with the framework by default
  + **Iván**: And internally we will use jakarta annotations?
  + **James**: There was a slight hiccup with Providers where the jakarta dependency may not be on the classpath, so we created our own Provider annotation and mapped to that
+ Looking to tackle supporting Nullables as a stereotype

#### Iván
+ Working on the guides, made a number of PRs yesterday that have been merged
+ Added a job to check guides against the next snapshot versions
+ Created the index
+ Worked on updating Flyway module to the latest version
  + Tried to do a release this morning and it failed, working with Álvaro to fix that
+ I've been reviewing a few PRs that Sergio sent to the guides
+ Reviewed Sergio's guide video this morning
+ Gradle plugin and the GraalVM dynamic version
  + **Graeme**: The GraalVM team said it was unusual that we were using static images
  + **Álvaro**: By default native images are dynamic
  + **Graeme**: I think we are the only framework using dynamic images
  + **Graeme**: They were also surprised that we were using the Alpine GC image
  + **Álvaro**: Maybe the answer is that we should change the base image
  + **Graeme**: Yeah, I can run that by them again and get back to you.  For the time being we can leave them as is.
  + **Graeme**: Right now, it is broken against the latest Alpine image
  + **Iván**: That was part of the discussion that we shouldn't just be using the latest image but instead using one that we know works
  + **Graeme**: What if there is a security vulnerability?
  + **Álvaro**: We could update to the latest version that we know works without having to always use latest

#### Graeme
+ Working on the updates to the messaging annotations
+ Had to go down a bit of a rabbit hole with annotation mappings
+ In general I want to get these annotations in place because there is some interest at Oracle on the messaging capabilities of Micronaut
  + Right now, we have different annotations per implementation but we should be able to unify them
  + **James**: I don't think you'll be able to get away from vendor-specific annotations for things like a QoS
  + **Graeme**: Right, for vendor-specific things we'll have to provide ways to configure those
+ Working on interceptor binding.
  + We have an issue right now that I'm trying to fix fo 2.4
  + It isn't possible to add interceptors to existing annotations.
  + You have to create a Micronaut annotation and map that to an existing annotation
+ Regarding the Jakarta stuff, I think we should have support for our own versions of @Inject and @Singleton and for Micronaut 3 we should make both javax and jakarta optional
  + That way people can choose what they would like to use and the fewer dependencies is a good thing
  + **James**: Is the benefit of having our own that users don't have to use javax or jakarta?
  + **Graeme**: Yes.  I mean it is one less jar
  + **James**: We can mark javax as compileOnly and then we don't have to expose it
  + **James**: It might be good to have those so that people can just use them and don't need to add anything else, but I don't think this is a big deal
  + **Graeme**: One issue is that if a user is using Jakarta they will need to have both Jakarta and javax.  Also, we might be using it a runtime
  + **James**: Perhaps.  If we are, then I agree

#### Álvaro
+ Working on removing Bintray.
+ There is a new version of the internal build plugins.
+ As Iván suggested this morning, there are a few things that aren't working
+ We are deploying to Maven Central to the new infrastructure, however I haven't changed the default release workflow and have left the central sync to be a manual step because it is something that can't be reverted
  + **James**: What if we have it as a part of the release workflow and also having it as a separate step that you have to do?
  + **Álvaro**: Yeah, that is something we can choose to do
  + **James**: From my perspective, it should be a part of the workflow and also a separate step
  + **Graeme**: I think that will be the best arrangement as well
  + **Álvaro**: Maybe it should be the first step so that if it fails you don't do anything else
  + **Álvaro**: In my experience, this is responding better than we have seen before.  I think they have a few organizations working on it
  + **James**: I have had a build fail in the past due to the docs
  + **James**: If the goal is to have one step that you can retry, we can always manually publish docs if that fails
  + **Graeme**: I'm OK with it going first.  In my experience it is the most likely thing to fail.
  + **James**: Yeah, let's go forward in having central go first and if it fails we'll just run it again
+ We are using the newest and latest version of the nexus publish plugin.
  + We were using a trick in Kotlin before where if you were to do the publish and closing on a single call it would fail, so we introduced an option so that it would run first with publish and then second with close
  + This no longer works
  + **Graeme**: Is the problem fixed or are we unable to release Kotlin?
+ Starter also needs to be changed to publish to Maven Central since it isn't using our plugins and has it's own build
  + **James**: Starter publishes to Central
  + **Álvaro**: Yes it does, but it also publishes to Bintray
+ **James**: I think we should modify our documentation around using snapshots because until we publish every module they might have to use both Bintray and Central
  + **Álvaro**: All the modules will get new snapshots once the PRs are merged
  + **James**: I do think it is worth pointing out that it changed and why
  + **Álvaro**: Please do not try doing a release or merging the workflow changes until Iván and I test them.  I'll write some instructions when this is ready

#### Burt
+ Working on JMS
  + Playing with making a GraalVM function to send a JMS message to work towards a blog post and JMS guide
+ The Pulsar PR is good, but needs some documentation and tests
  + The tests are really slow as it takes 10 seconds to start up the container for Pulsar
  + **Graeme**: You might want to look at the Micronaut Data tests as they only use one container for the whole test suite
  + **Burt**: There is already one container for all of the tests
+ The person that wrote the initial JMS PR sent a PR for exception handling but it is a really big PR
+ Have a couple of releases to do for some other modules, but I'll wait for the dust to settle on that
+ Sent some PRs for the docs, but I have about 200 more changes to do a PR for
  + I want to break these up into smaller pieces to make them easier to review
+ I've seen a few times that we always wrap logging calls on `isEnabled`, and I think the best practice to use the placeholders for the formatting of output and then we don't need the enable checks
  + **Sergio**: I read the docs and I think Burt is correct.  If you use parameterized logging we don't need the enabled statement
  + **James**: I think the time it matters if when you are calling a method to get a value that will be passed in
  + **Álvaro**: Yes and it is easy to get in the situation where initially you didn't need the if and then after some refactoring now you should be using it
  + **Sergio**: I vote to remove it
  + **Álvaro**: I think it is safer to keep them
  + **James**: We aren't going to remove the if's everywhere because it wouldn't make sense to, and the potential cost is that someone makes a mistake
  + **Burt**: I will back off and not remove those checks where they aren't needed
  + **James**: Something about logging in general is that we apply logging rules somewhat randomly.  I think we are using DEBUG a lot where it should actually be TRACE

### Micronaut Data JDBC Join issue
+ **James**: In Micronaut Data JDBC, if you have multiple join annotations on a repository method, the query is created correctly, but the logic in the hasMany doesn't have the right logic to do a uniqueness check and the only way to fix that is to utilize equals and hashCode and have the result be a Set
  + **Graeme**: Seems like an issue we should fix
  + **Graeme**: We are walking a thin line with Micronaut Data JDBC in that we have a sprinkling of ORM type features in it.
