**Date:** July 15th, 2021

## Attendees

+ Sergio del Amo Caballero
+ Burt Beckwith
+ Cédric Champeau
+ Pavol Gressa
+ James Kleeh
+ Iván López
+ Graeme Rocher
+ Jason Schindler
+ Denis Stepanov

## Agenda

+ Current Development Activities

### Current Development Activities

#### James
+ Added the feature to add the HTTP dependency to starter
+ Started upgrading starter, but it started failing due to AWS
  + Started upgrading AWS and it started failing due to discovery client
    + Almost done upgrading discovery client
+ Submitted a deprecated

#### Iván
+ Working on the upgrade and discovered an issue with static resources in GraalVM
  + *Graeme*: This seems like a bug in Graal
+ Upgrading flyway and liquibase to the latest snapshot
+ Fixing GraalVM apps to use Reactor and I'm working on that

#### Graeme
+ Working Micronaut Data getting it compatible with Micronaut 3
  + It is actually working in a 3.0 app but I want to upgrade it and run the tests to verify that it is working
  + Part of doing that is working on the R2DBC and SQL portions
+ Worked up a patch for the security vulnerability
  + We have been issued a CVE number from GitHub
  + 2.5.9 includes the fix for this

#### Sergio
+ I have upgraded the reactor, rxjava2 and rxjava3 modules with the update to reactor in core
+ I have also upgraded the security and views modules
+ I created an issue with a checklist in Micronaut core for post M3 tasks
  + https://github.com/micronaut-projects/micronaut-core/issues/5757
  + **Team discussed upgrade process between core and modules**
    + **Team will all update this checklist and for next release will look into ways to optimize this process moving forward**

#### Burt
+ Working on guides
+ Implemented a Micronaut app that lets you play chess and am building a guide around that
+ **Team discussed approach for linking from guides to starter for new apps or to diffs for upgrades**
  + **Team decided to attempt to generate starter links for a single guide to see if it should be pushed to the remaining guides**

#### Denis
+ I finished the PR for class generation and rebased it on master
  + *James*: The performance improvements in that PR looked impressive.  It will be good to get it merged
+ I have some data issues with Oracle driver to look into
