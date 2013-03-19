There a are three client modules you can choose from:

* proprietary GWT module [atmosphere-gwt-client/server](Using-GWT)
This module uses its own transport mechanism and handler on the serverside. It has no other client dependencies, fully written in GWT, but does not integrate with Jersey. (Deprecated, in maintenance mode)

* Wrapper around atmosphere-jquery [atmosphere-gwt-wrapper](GWT-Wrapper)
This module is a thin wrapper around the atmosphere-jquery client and adds JSON and GWT-RPC object serialization on top. On the serverside an injector is used to handle the GWT-RPC serialization, this means it integrates well with existing Atmosphere Handlers. When using plain JSON on top of Jersey an interceptor is not even needed. (Preferred)

* Polling GWT-RPC [atmosphere-gwt-poll](https://github.com/Atmosphere/atmosphere-extensions/tree/master/gwt/modules/atmosphere-gwt-poll)
Single independent module to enable long-polling support on top of standard GWT-RPC AsynServices. Allows you to decouple the thread, do background processing in another thread and return the result when done.

## GWT Modules
An overview of the modules:

* [atmospere-gwt-common](https://github.com/Atmosphere/atmosphere-extensions/tree/master/gwt/modules/atmosphere-gwt-common)
Is a modules that contains some constants and interfaces shared among a few modules

* [atmospere-gwt-extra](https://github.com/Atmosphere/atmosphere-extensions/tree/master/gwt/modules/atmosphere-gwt-extra)
This module contains some high level features not needed for basic implementations. Like AtmosphereProxy which enables inter-window communication

* [atmosphere-gwt-jackson](https://github.com/Atmosphere/atmosphere-extensions/tree/master/gwt/modules/atmosphere-gwt-jackson)
Support module to provide serverside JSON serialization. Integrates with atmosphere-gwt-server and atmosphere-gwt-wrapper

* 