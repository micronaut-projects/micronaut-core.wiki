**Date:** October 12th, 2021

## Attendees

+ Sergio del Amo Caballero
+ James Kleeh
+ Matthew Moss
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Released 3.1.0 yesterday
+ Started working on fixing some issues
  + Upgraded jsync to use Reactor instead of RxJava2
  + Fixed issue with filters that use the proxy client

#### Sergio
+ I pushed a Google Cloud Function guide that is ready for review
+ I wrote a blog post about filters with regular expressions
+ A user has offered to write a PR for Security for paseto token support
  + https://github.com/micronaut-projects/micronaut-security/issues/504
+ I put together notes from our 3.2 planning and placed it in a discussion
  + *James*: In the past we used a Wiki for planning.  I'll combine your notes and mine and put them in the Wiki

#### Denis
+ Continuing on Micronaut Data Criteria API
  + https://github.com/micronaut-projects/micronaut-data/issues/89
+ Looking at an issue in core where Log4J2 isn't working with Graal
+ Also looking at this issue: https://github.com/micronaut-projects/micronaut-core/issues/6266

#### Matthew
+ I'm getting started looking at some issues that I found with servlet serving static resources
+ Reviewing Sergio's work on AWS security filters: https://github.com/micronaut-projects/micronaut-aws/pull/1194
