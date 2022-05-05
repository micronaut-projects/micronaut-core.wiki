**Date:** May 5th, 2022

## Attendees

+ Sergio del Amo Caballero
+ Cédric Champeau
+ Andriy Dmytruk
+ Jonas Konrad
+ Dan Hollingsworth
+ Jason Schindler
+ John Shingler
+ Dean Wette

## Agenda

+ Planning and Technical Discussion

### Planning and Technical Discussion

#### John

* I have a few PRs for starter and some other things to merge
* GCP stuff is now working with native

#### Dan

* I got the problem-json project migrated to use Gradle catalogs
* Currently working on the JAX-RS project to allow you to get URI information from the annotation

#### Andriy

+ I have done some changes to the OpenAPI generator and am otherwise working on guides

#### Dean

+ I've been working on the petstore upgrade
+ I went through the micronaut-email guide and I got it all working but when I try to run the unit tests, they fail
  + They are also failing on the completed exercise and in the petstore app
  + Sergio: It is surprising that these are failing.  I'll try to run these tests
+ *Team discussed usage of Micronaut Email module and the DTO vs Builder mechanisms*
+

#### Cédric

+ I have enabled the test selection on our builds so builds should be faster and only run tests that are likely to give you problems
  + If you see some issues, please let me know and I can take that to the Gradle team
+ I have spent some time working on specs for improved test resources in Micronaut.  Specifically using test containers
  + Ideally I would like to have a private repo with a wiki to share this information

#### Sergio

+ I have created a project board with issues that we need to do before 3.5.0
  + https://github.com/orgs/micronaut-projects/projects/11/views/1?layout=board
+ I have merged a bunch of guides and will merge a few more later today

