Here are the resource to get you started with jubilee:

* [Running as rack server](https://github.com/isaiah/jubilee/wiki/Installation-and-Setup)
* [Configuration](https://github.com/isaiah/jubilee/wiki/Configuration)

You can use all the ruby api shims of vert.x, following are the most outstanding features offered by vert.x, for the others, check out document on [vert.x site](http://vertx.io/core_manual_ruby.html). The only difference is that you should require the Vertx instance from Jubilee:

```ruby
vertx = Jubilee.vertx
# instead of
vertx = Vertx::Vertx.vertx
```

Note that most of the functionality requires a vertx instance, which is only available when running in a vertx container or in jubilee server, e.g. it will throw NPE if the code is invoked by a rake task.

* [Using EventBus](https://github.com/isaiah/jubilee/wiki/Event-Bus)
* [Using SharedData](https://github.com/isaiah/jubilee/wiki/SharedData)
* [Clustering](https://github.com/isaiah/jubilee/wiki/Clustering)

* [Benchmarks](https://github.com/isaiah/jubilee/wiki/Benchmarks-against-other-jruby-commandline-webservers)

