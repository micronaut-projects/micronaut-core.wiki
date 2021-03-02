**Date:** Mar 2nd, 2021

## Attendees

+ Sergio del Amo Caballero
+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Denis Stepanov
+ Jason Schindler

## Agenda

+ Current Development Activities
+ 2.4 Release Progress
+ Open Discussion

### Current Development Activities

#### James
+ Been doing bug fixing for 2.3
+ Come across a case with our Bean Introspection module where we have to fall back to introspection due to the Jackson API
+ Started working on changing the format of errors
  + **Demonstrated Error Format Changing**
    + **Sergio**: I would like to try this with something I am working on once you have it on a branch
    + **James**: I'll push it now

#### Sergio
+ Working on support for applying Gradle plugins in the features within Starter
  + Going to clean up the PR and assign it to James

#### Iván
+ Working mostly on the guides
  + Yesterday found an issue with Groovy and Maven and posted a discussion
  + When the gmaven plugin encounters a `$` it changes it to a `.`
    + https://github.com/apache/groovy/commit/561fad780794a5ac6be81818d2f123496e6c9bad
  + They are going to try to find a way to do this without changing a dollar to a dot
  + In the meantime, users cannot use Groovy with Maven applications.  Since this has been a bug for a long time, this probably doesn't come up very often
  + In the guide, I skipped Maven tests to get around this
+ Working on AWS module with Palo
+ Working currently on the Eureka guide but it is tricky because in Java they are in Spock and in Kotlin they are in JUnit
+ Tried the latest snapshot with Micronaut Data and Micronaut 2.4 snapshots with GraalVM and everything was passing, so we should be good for release on Monday

#### Palo
+ Oracle Cloud and Kuberenetes PRs have been merged
+ AWS Support for Oracle
+ Wrote a strict client and a parameter store client to prove that these work because there were some issues filed in the AWS parameter store integration
+ Helping the guys that are working on Oracle Coherence module for Micronaut
  + Adding a BOM there
+ Also finished AWS lambda workflow for starter, but I need to create a PR
+ I think we need to investigate increased memory requirements for AWS Lambda in 2.4 and perhaps announce something
  + **Sergio**: I think we should investigate this before announcing anything.  It is just a basic Hello World project

#### Graeme
+ Found why the PR for my annotation metadata was failing and I fixed it and merged it
+ Working on r2dbc tests.  They pass locally for me but they fail on GitHub actions for Postgres but not the other classes
+ It seems like a testcontainers bug
+ Found an issue where sometimes Micronaut does not pick the right constructor

#### Denis
+ Just started working on bugs in Micronaut Data
  + I'm in a pattern where I fix a bug and write a test and then find a new bug

#### Jason
+ I put a discussion in GitHub regarding the labels we are using.  Basically what is happening now is the combination of labels and repos push terraform over the GitHub API limit so the plan is unable to run.
  + What I would like to do so put the labels in two sets.  One that applies to a core set of repos (like core, docs, and guides) and another that apply to all repos
  + **James**: Can we make it where we remove the relates-to labels completely but don't remove the existing ones from the repository?
  + **Jason**: Yeah, I can remove them from terraform state and then update terraform not to manage them
  + **Sergio**: The `relates-to: graal` label is helpful.
  + **Jason**: I can keep that one in the managed set.  I can also add others back in if we find others that are generally useful across all repositories

### 2.4 Release Progress

+ **James**: Does anyone see any blockers for releasing 2.4?
+ **Sergio**: I would like us to freeze the features in starter because we need some of those to be in place for the guides
+ **James**: I'm planning on doing a release of 2.3 today.
