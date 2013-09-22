The SharedData provides a convenient way to temporarily persist information, they can be accessed anywhere in your rack application.

There are two different DataStore classes that you can use:

The SharedHash is used to store key value data, you can get the hash by:

```ruby
hash = Vertx::SharedData.get_hash('demo.myhash')
hash['some-key'] = 'some-value'
```

And then, in another location:

```ruby
hash = Vertx::SharedData.get_hash('demo.myhash')
puts "value of some-key is #{hash['some-key']}"
```

To use a shared set, first get a reference to the set.

```ruby
set = Vertx::SharedData.get_set('demo.myset')
set.add 'some-value'
```

And then, in another location:

```ruby
set = Vertx::SharedData.get_set 'demo.myset'
# Do something with the set
```

Note that the SharedData is not shared across different jubilee instances in cluster mode, that will be fixed in future version. 