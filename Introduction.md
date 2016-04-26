Conifer is a general purpose framework for adding real time collaborative scripting capabilities to your existing application.

## General
Conifer does not assume anything about your main application. As long as your application can talk to Conifer actor system (currently via HTTP), we're good.

## Not a Scripting Language
Conifer does not enforce nor provide a scripting language. It has its own IR (Intermediate Representation) that resembles virtual machine instructions. You can use any language as long as the compiler to our IR exists.

We know that this is easier to be said than done. After all, Conifer have not even been finished, it is unrealistic to write a compiler for it. Therefore we will provide a model compiler from a subset of JavaScript to our IR.

## Interfacing With Main Application
You can reuse your application code via the use of `Delegate` actors.