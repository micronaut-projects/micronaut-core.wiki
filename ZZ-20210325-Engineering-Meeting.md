**Date:** Mar 25th, 2021

## Attendees

+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Jason Schindler

## Agenda

+ Current Development Activities
+ @Any Annotation Discussion

### Current Development Activities

#### James
+ Continuing removing deprecated things in Micronaut 3
+ Discovered an issue with WebSockets but having issues recreating it in a test
  + Original web socket implementation doesn't accept messages on multiple frames
  + I wrote a new test but it fails every few times it runs and I don't understand why
  + **Sergio**: Will this go into 2.4?
  + **James**: Yes
+ Looking at an issue with Micronaut Test supporting multiple data sources
+ In the current version of Micronaut, if there is no Bean introspection, the BeanMap will default to reflection, and that is marked as deprecated
  + I've been working under the assumption that we no longer want to support this for Micronaut 3.  Does anyone have any thoughts?
  + *Group agreed that we want to throw an exception in this scenario*
+ I will have a PR soon that removes almost all of the deprecated items
  + There are a few things that I'll keep for the time being because they are being used in other places

#### Iván
+ Reported an issue for the Introspected item we discussed a few days ago
+ Sergio created a LDAP application with Java 11, but it fails with a strange error with Java 8 with native image
  + I reported an issue on the GraalVM side for this
+ Upgraded and released new versions of Flyway and Liquibase modules
+ Adding the 2.5.x branch to the GraalVM CI
+ Working on the Gradle plugin trying to add information for GraalVM
  + **Graeme**: For that, you want to register the static resources that are in the project as inputs
  + **Graeme**: You can hook into the process resources task or specify the resources as inputs
  + **James**: We talked about putting this in a separate plugin, are we still doing that?
  + **Graeme**: I don't think this necessarily needs to be a whole new plugin
  + **James**: Given we already have a Graal plugin, I think it makes sense to put this there

#### Sergio
+ Worked on the views module
  + Soy template integration
  + There is another PR from someone involved with Soy that removes methods from the public interface, and we cannot merge it as it is a breaking change
  + Also, we have documentation from Soy in our Micronaut documentation that I don't think we should have

#### Graeme
+ Working on constructor interceptors right now
  + **James**: As in the ability to apply AOP advice to constructors?
  + **Graeme**: Right
+ I have an open PR still for the BeanProvider refactor
+ I have other CDI updates that I'd like to get agreements on because they are mostly required
  + CDI supports @Named without a value
    + **James**: I'm not a fan of that but I think as long as the javadoc clearly explains what happens when there isn't a name
  + When a bean is dependent, it's pre-destroy methods are called before the bean it is depends on is destroyed
  + CDI allows you to use @Inherited which means when you put in on an annotation it will automatically be applied to subclasses
    + **James**: The annotation processor stuff will only process a class if it has one of the supported annotations, so we'll have to change it to process everything
    + **Graeme**: I don't think we can do that.  You would still need some kind of bean annotation on the child class
    + **James**: So you aren't inheriting the scope, you are just inheriting the qualifiers?
    + **Graeme**: It talks specifically about qualifiers
    + **James**: AOP Advice is already sort of inherited right?
    + **Graeme**: Maybe.  I think if we want to implement this properly we might want to consider requiring AOP advice to include @Inherited to determine if we should do that or not
    + **James**: I don't see any major issues
  + CDI will pick the highest priority bean to inject if there are any beans with priority annotations on them
    + **James**: There are cases when you have a list of things and there is no good reason to inject just one of them.
    + **Sergio**: Originally in Micronaut 1, we were just injecting the first one we found
    + **James**: This will be a little better in that it will at least be deterministic

### @Any Annotation
+ **James**: I wanted to discuss the `@Any` annotation as a group
+ **Graeme**: The purpose is when you want to inject something without worrying about a no bean exception or a multiple bean exception
  + **Graeme**: According to CDI if there are multiple candidates it still follows priority
  + **James**: So if there is no clear winner will a exception be thrown?
  + **Graeme**: Yes
  + **James**: So if `@Any` is on a simple type, it should inject the highest priority one, and if it can't be determined it throws an exception
  + **Jason**: If there are no candidates, does it throw an exception?
  + **Graeme**: Yes, in the case of a simple type it will throw a NoSuchBean exception
  + **Sergio**: This also provides a mechanism to delay initialization for things like a list
  + **James**: I wanted to get the groups opinion on if we want to include this
  + **James**: Given that it is adding some things that we don't support, I'm OK with adding this in
  + **Sergio**: This improves also the injection of generics right?
  + **Graeme**: In 3 you will be able to select which bean to inject based on the implementation without using `Named`
  + **James**: Does it handle nested generics?
  + **Graeme**: Nested generics will be handled
  + **Graeme**: If you have any other comments, please let me know
  + **James**: I'll try to review and get it merged today
