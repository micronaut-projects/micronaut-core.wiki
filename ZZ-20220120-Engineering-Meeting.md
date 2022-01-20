**Date:** January 20th, 2022

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ Andriy Dmytruk
+ Pavol Gressa
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Graeme Rocher
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ John Shingler
+ Tim Yates

## Agenda

+ Current Development Activities
+ Dependency Management Discussion
+ Framework Development Leadership Panel Process Review

### Current Development Activities

#### James
+ We published a CVE and cut a release for that
+ We released 3.3.0.M1
+ I spent a lot of time reviewing the email project yesterday and the day before
+ Continuing on KSP as usual

#### Sergio
+ I discussed a PR with James yesterday which adds an async email sender
  + I've done all the changes and I'm trying to make it pass in CI
+ I have reported a small bug in the AOT module which I think Cédric has already submitted a PR for

#### Álvaro
+ I am taking over Cédric's PR for the Maven plugin AOT integration
  + I will follow-up with the changes for starter
+ I reached out to Chocolatey about our CI failure
  + They suggested that we update to the latest version
  + There is also a debug argument that we could add
  + I will wait for the next release and see how it goes

#### Palo
+ I made some updates to the build plugins
+ I have some PRs that are waiting for code review related to the operated
+ I found a bug in the Oracle cloud module that it isn't working with the latest sql module, but I have a fix for it
+ I want to have a discussion regarding our dependency resolution process

#### Graeme
+ I have been reviewing PRs
+ I am working on CDI again
  + I am working through more test failures
+ Along with Denis, we got the Micronaut Data and Mongo PR merged
  + Draft documentation can be found here: https://micronaut-projects.github.io/micronaut-data/snapshot/guide/#mongo

#### Cédric
+ I resumed my work on Micronaut AOT against the 3.3 milestone
+ I have also resumed my work on splitting the plugins into minimal plugins for apps and libs and keeping those separate from things like docker

#### Tim
+ Yesterday I was working on untangling the SSL settings
+ This morning I've been working on removing the handler from the pipeline if we aren't doing any access logging
+ I'm currently reviewing the Micronaut Email PR
  + *Team discussed implementation of attaching access logs to channels*

#### Andriy
+ I made some changes that were proposed to the OpenAPI server implementation
  + I had to leave some wild-card imports because some areas need to use a lot of dependencies
  + Updated my PR

#### Iván
+ I have been working on OpenAPI
  + I updated the module to 3.3 M1
  + I have fixed a few issues
  + My plan is to release a new version before we release 3.3
+ GraalVM has postponed their release until next Tuesday
  + *James*: I think it makes sense to wait a day or two for our release and hopefully they don't delay again
  + *James*: If it looks like their release is delayed further, we'll release with the prior

#### Jonas
+ Released the TOML module
  + Cédric replaced the Jetbrains parser generator and i fixed the grammar
  + Created a PR for the inclusion of the milestone release into the core bom
  + The starter PR is still a draft, and I probably won't work on that for a while
+ Next in my backlog is serialization generator porting

### Dependency Management Discussion
+ *Team discussed dependencies managed in the core module vs the ones in dependencies and how to keep them updated*
  + *Team decided that all modules that expose a dependency should publish their own BOM*
    + There could be exceptions to this.  For example: Jackson dependencies in core
+ *Team discussed managing dependency updates*
  + Grails uses renovate and seems happy with it
