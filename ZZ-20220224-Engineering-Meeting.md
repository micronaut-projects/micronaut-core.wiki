**Date:** February 24th, 2022

## Attendees

+ Sergio del Amo Caballero
+ Andriy Dmytruk
+ Jonas Konrad
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ John Shingler

## Agenda

+ Current Development Activities

### Current Development Activities

#### John
+ Continuing on guides
  + *Sergio*: I sent an email to you.  I've sent some messages to folks in GCP and AWS to get some feedback on those guides

#### Andriy
+ I'm using the Twitter API to do the client guide
  + Would it be a problem to get some client credentials generated for the tests?
  + *Sergio*: If possible it would be good to use the GitHub API or another API that doesn't require credentials
  + *Andriy*: The problem is that there should be an OpenAPI description file
  + *Sergio*: If you think it is a good example, use the Twitter one

#### Graeme
+ There has been some issue reports in Micronaut serialization and I'm doing PRs on those
+ The static analysis reports we have have been showing some issues, so we need to work through those
+ I was going to deliver a talk at a conference tomorrow, but it has been cancelled
+ Denis wants to do another release of Micronaut Data and MongoDB
  + He is getting close and it looks really good

#### Matthew
+ I have a potential solution regarding the ordering of the disposal of beans with scheduled methods
+ Meanwhile I have some other GitHub issues I'll be looking at

#### Sergio
+ I updated the Graal tests yesterday but the pipeline is failing and I think merging 3.3 up into 3.4 might fix it
+ During this year I think it would be good to add options to Starter to select a cloud provider
+ I've merged the guides from John
+ I think the bug I've been working on in Xray and I think it is close to working now
