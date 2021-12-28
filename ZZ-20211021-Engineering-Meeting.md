**Date:** October 21st, 2021

## Attendees

+ Burt Beckwith
+ James Kleeh
+ Jonas Konrad
+ Iván López
+ Matthew Moss
+ Graeme Rocher
+ Jason Schindler
+ Dean Wette

## Agenda

+ Current Development Activities

### Current Development Activities

#### Matthew
+ I've been looking at the AWS issue.
  + I have a lot of progress on converting the Lambda Proxy to a pattern that better fits what we are doing elsewhere
  + I have a few failures I'm looking at, but I think this should be done very shortly

#### Iván
+ I spent some time yesterday upgrading to the new GraalVM version for the apps and the CLI
  + I saw that a few apps have failed due an artifact that isn't available on central
  + I also saw that the grpc module failed.  I reported an issue that Graeme has fixed
+ And now I'm back to working on OpenAPI

#### Jonas
+ I finally got the websocket PR merged
+ I'm working on HTTP2 stuff
  + The Push API is coming along nicely and it works with chrome now
  + Graeme would like to move it to another interface
    + *James*: I have another concern in addition to Graeme's.  This currently only works with Netty
    + *James*: I don't know what the best answer is for this, but because it is specific to servers and specific to Netty it shouldn't be in that place
    + *Jonas*: I'm not opposed to putting this into another interface
    + *Graeme*: There is already downstream differences between the request interface and different implementations
    + *Graeme*: For example, the Servlet Http Request
  + I'm also not sure about copying headers into a server push that goes back to a client.

#### Burt
+ I'm wrapping up the x509 stuff that I've been working on
  + I need to wrap up the tests for this, but I'm mostly done

#### Graeme
+ I'm working on the JSON items and progressing
+ I've been reviewing a lot of PRs and all the good work that people are doing

#### James
+ I've been trying to progress the KSP and I found a blocker in that it is not returning values from the annotations correctly
  + I may spend some time in the internals of KSP to see if I can figure it out
+ I'd like to do another patch release as soon as we're done with the Servlet updates
