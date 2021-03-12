**Date:** Feb 18th, 2021

## Attendees

+ Sergio del Amo Caballero
+ James Kleeh
+ Iván López
+ Álvaro Sánchez-Mariscal
+ Jason Schindler

## Agenda

+ Current Development Activities
+ Issues for Consideration
+ Open Discussion

### Current Development Activities

#### James
+ Fixing bugs in 2.3 to likely do a release tomorrow assuming that the build plugins have been updated
  + **Álvaro**: I sent a pull request for that
  + **Iván**: Álvaro set a PR to update the build and I've been working on it because there are a number of things that we have to manually change but it still fails with BOM issues
  + **Sergio**: It looks like Gradle doesn't think our BOM is validated
  + **Iván**: We don't have to move to the latest Gradle now.  We are getting this error in multiple modules.  If we keep 6.5.1 in that PR the issue doesn't occur
  + **Álvaro**: It looks like this is only happening in the BOM check, we could skip the BOM check and then move on
  + **Iván**: What if we are creating invalid BOMs?
  + **Álvaro**: The BOM is valid from Maven's point of view.  The BOM check was an attempt to make sure that the items included in the BOM are resolvable
  + **Sergio**: Could we do a request against the Maven Central API for each API to check it instead of trying to do it in a project?
  + **Álvaro**: There is a better way to do that related to what I've been working on this morning.  There is an API that does exactly this using ArtifactResolution.
    + See: https://github.com/micronaut-projects/micronaut-starter/pull/661/files#diff-b8a91e5829968502565a385d2c1b2393f8e3f4764f9bdb1e5b572031fc2eadfd
  + **James**: If we updated Micronaut to use this method of resolving from the Maven Central, those versions wouldn't be in Maven Central yet
  + **Álvaro**: Iván, I can take a look at core and see if this can be replaced
  + **James**: If I try to release, what will happen
  + **Iván**: It will work but it will use the old infrastructure
  + **James**: There are some important updates I would like to get out and it seems like this will take longer than a day.  I'd like to do a patch release tomorrow
  + **Álvaro**: I'm hoping to get starter and core done by today
  + **James**: When you're done, just let me know what the state of it is

#### Álvaro
+ I've been working on the starter PR
+ I've tested the snapshot publishing to the new infrastructure and that works
+ I tested doing a release in central, and there were some failures on the javadoc
  + The good news is I can test this without doing the full release

#### Sergio
+ I continued with my starter PR, but it isn't finished yet
+ Migrated some of the older guides to the new guide infrastructure
+ AWS has a service called Secret Manager with almost the same API as Parameter Store with the difference being that you can add a lambda a month to automatically rotate keys.  Do we have support for that?
  + **James**: Not that I know of
  + **Sergio**: I may add support for that
  + **James**: It is tricky to ensure that the properties are applied in the right order based on their environment, so we need to make sure that we respect the order of environments

#### Iván
+ Yesterday I was working on the guides
  + Reviewed some of Sergio's PRs
+ Updated all of the modules to use the new version of the build plugins so now if we want to release a new version of a module it should work
  + The JMX module is failing when publishing snaphots
+ Released Micrometer 3.3.0
+ Worked on the upgrade core PR that I mentioned before
+ This afternoon I have the GraalVM advisory board meeting.  If something important comes up I will let you know

### Issues for Consideration
+ https://github.com/micronaut-projects/micronaut-core/issues/4926
+ https://github.com/micronaut-projects/micronaut-core/issues/4446
