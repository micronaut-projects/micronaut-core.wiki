**Date:** June 23rd, 2022

## Attendees

+ Cédric Champeau
+ Andriy Dmytruk
+ Jonas Konrad
+ Álvaro Sánchez-Mariscal
+ Jason Schindler
+ John Shingler
+ Denis Stepanov
+ Dean Wette
+ Tim Yates

## Agenda

+ Planning and Technical Discussion

### Planning and Technical Discussion

#### Tim
+ Yesterday I finished up using Hashicord Vault
  + There is a desire to switch this to testresources which I got working and is now setup
+ I've been looking at NubeGen which generates actions to publish to Azure

#### Álvaro
+ I've spent the last few weeks at some conferences
+ I need to catch up on the maven support for testresources which is behind

#### Andriy
+ I was working on the validation changes inside the inject processor
  + I noticed that there are classes for parameters and for a class
  + The class element sometimes is used represent other things and I think there needs to be some additional annotations
  + Jonas: I had similar issues when I did the serialization stuff and I never found a good solution
  + Jonas: I think you should talk to Graeme and he may be able to help

#### Denis
+ I was working on upgrading Jooq to the latest version which is using Java 11
+ I realized I broke some transactional support.  I'm trying to fix it but it is a bit complicated

#### Cédric
+ I was in paris for a conference that went very well
+ I'm working on the testresources support
  + This morning I paired with Tim and we found a couple of bugs that I've fixed and will be releasing another version soon

#### Dean
+ I finished up the starter features for CI for GitHub, Google Cloud Build and AWS Code Build
+ Sergio asked me to look into Keycloak.  We have a draft guide for that that I'll be looking into
+ I've also responded to 2 issues that deal with the health endpoint where the user omits the trailing slash for modifying the base URL
  + I think I'll do a PR in the docs to clarify that
