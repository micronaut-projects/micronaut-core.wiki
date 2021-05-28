**Date:** May 20th, 2021

## Attendees

+ Burt Beckwith
+ Jeff Brown
+ Paul King
+ James Kleeh
+ Iván López
+ Petr Novotny
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### Paul
+ I wanted to do a bit of a heads up on Groovy 4
  + I've just done the beta1 version of Groovy 4
  + I wanted to spend a couple minutes on a few topics just so that everyone know what is coming
+ The Maven coordinates have changed away from codehaus
+ There are some package changes
  + XmlSlurper
+ Groovy 4 is indy only
  + If you are using Groovy 3, you may have stuck with the classic bytecode and that won't be available in 4
  + There was quite a few places where indy byte code wasn't as efficient
+ Groovy 4 only has the parrot parser
  + In Groovy 3, there was still a backdoor to use the old parser that will go away in Groovy 4
+ We can happily use Java records and are doing some experiments with doing some records with annotations
+ There is now support for querying collections
+ We've now got improved annotation support for type annotations on generics
  + We are still incubating this feature and it may change so we are looking for some feedback here
+ **James**: On the Java side, you can separate the class path for the AST phase and the actual classpath of the annotations whereas in Groovy there is no way to separate the things that are needed for AST
  + **Paul**: That's true.
  + **James**: The example use case is that we are switching from javax to jakarta inject annotations and if we add javax it would have to be available on the users classpath
  + **Paul**: It would be useful to have that as an issue in Jira.  Even if we don't get to it right away

#### Burt
+ Iván updated the guides to 2.5.4 and I think that means I can update my guide to use the now BOM
+ In a guide, the application.yml has some items that need to be configured but will be specific to the user so it will never pass
  + **James**: Can you do a specific configuration in the test to connect to a container?
  + **Burt**: That is a good idea
+ I'm looking into splitting the validators for Micronaut 3 and I have a question about naming
  + If we do v1 and v2 then someone can choose to keep the old one
  + **James**: I would go with something like validator-legacy because I don't think we would update it much
  + **Graeme**: That will make maintenance more complicated
  + **James**: Outside of Micronaut, what are people doing in the Kotlin space for validation?
  + **Graeme**: I think a lot of Kotlin developers do manual validation
  + **Graeme**: There is also a library called Valiktor
  + **Graeme**: We will also need to update starter so that Groovy and Kotlin users continue to get the old validation module
  + **James**: There haven't been many changes to validation in recent history.  While I think it is possible that we may want to make updates for Kotlin or Groovy users I don't think we should make things more complicated to allow for that
  + **Graeme**: What if we just keep the module name the same and in starter and people can use versioning to specific which version people want
  + **James**: So we wouldn't use the BOM for the new version?
  + **Graeme**: The new version can be in the BOM and Kotlin and Groovy users can specify the older version
  + **Burt**: I don't know about that.  People could easily try to use the latest version and it would break
  + **James**: I think the codebase will drift farther apart as time goes on and separating them makes sense to me
  + **Burt**: It looks like Groovy and Kotlin are working on catching up so I don't think we will be doing this forever
  + **Iván**: I think it makes sense to have two different projects and keeping the same branch structure someplace because GitHub actions make some assumptions based on the branch structure
  + **Denis**: We should have two projects
  + **Graeme**: So we copy/paste the existing code to new modules and clean up the javax references?
  + **James**: Yeah
  + **James**: As far as the name we can go with validator1 or validator2 or something like that

#### Graeme
+ I've been working on the CDI stuff.  I keep hitting little bugs and submitting PRs
+ I'd like to go through some of the PRs I submitted the past few days to get some feedback
  + *Graeme presented PRs to the team*
    + https://github.com/micronaut-projects/micronaut-core/pull/5458
    + https://github.com/micronaut-projects/micronaut-core/pull/5457
    + https://github.com/micronaut-projects/micronaut-core/pull/5465
    + https://github.com/micronaut-projects/micronaut-core/pull/5438

#### Iván
+ I've been working on my modules and upgrading to the latest Micronaut
+ This morning I saw that the liquibase guys released a fix that we needed for GraalVM
+ I'm also working on the GraphQL module
  + The GraphQL has a lot of examples in the repository and I want to move them into guides
  + Some of the examples are being used for the documentation and I will put those in the docs-examples
  + **James**: Did these have tests?
  + **Iván**: No, I need to add tests as well

#### Denis
+ I've been working on some GraalVM issues that I've been assigned around messaging
+ There is an issue that I mentioned on Gitter where there is code that checks what items are bindable and on GraalVM it comes back empty that I am investigating

#### James
+ I released Micronaut 2.5.4 and that included the Netty bug fixes we were waiting for
+ I'll be starting the Micronaut 3.0.0.M1 release today
+ Still working on the jakarta inject conversion
+ I was getting confused by the tck because apparently it behaves differently if there are Override annotations
  + I think we should revisit this as I don't think the behavior should change based on the override annotation
+ Currently we require @Inject to be on any sort of method in order for it to be injected and the TCK implies that isn't the case and that it would work if the annotation was on a method of a parent class
+ Then there is the final issue with the TCK that involves the inheritance of modifiers when they shouldn't be
