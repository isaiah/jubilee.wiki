It allows server side modules to communicate between each other, no matter if they are located in different projects, or different jubilee instance of the same project.
It even allows client side JavaScript running in a browser to communicate on the same event bus. 

The event bus forms a distributed peer-to-peer network spanning multiple server nodes and multiple browsers.

The event bus API is incredibly simple. It basically involves registering handlers, unregistering handlers and sending and publishing messages.

For more details, checkout the vertx document about [event bus](http://vertx.io/core_manual_ruby.html#the-event-bus).
