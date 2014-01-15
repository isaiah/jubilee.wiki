Installation
------------

    $ jruby -S gem install jubilee

Jubilee requires JRuby 1.7.5+ or later, and JDK 7+

Build from source
-----------------

Checkout the source from [github](https://github.com/isaiah/jubilee), go to the root directory of the project

```shell
bundle && bundle exec rake install
```

Get started
-----------

    $ cd a-rack-app
    $ jruby -S jubilee

Setup
-----

If you use bundler, you might want to add `jubilee` to your Gemfile

    $ jubilee

or if you prefer to use the rack handler(e.g. development) use:

    $ rails s jubilee

or

    $ rackup -s jubilee