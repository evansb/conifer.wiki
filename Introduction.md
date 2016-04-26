Conifer is a general purpose framework for adding real time collaborative scripting capabilities to your existing application.

## General
Conifer does not assume anything about your main application. As long as your application can talk to Conifer actor system (currently via HTTP), we're good.

## Not a Scripting Language
Conifer does not enforce or provide a scripting language. It only has IR (Intermediate Representation) that resembles virtual machine instructions. As long as the language can be compiled to our IR, we're good. This is easier to be said than done, after all Conifer have not even finished, it is unrealistic to find someone who wants to write a compiler for it. Therefore we provide a compiler from a subset of JavaScript to our IR which will be scrapped once we reach 1.0.