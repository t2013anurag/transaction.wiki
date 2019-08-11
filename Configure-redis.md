## Install [Redis Gem](https://github.com/pusher/pusher-http-ruby)

`$ gem install redis`

Initialize redis as defined in [Official Documentation](https://github.com/redis/redis-rb/blob/master/README.md)
Once the client is available it can be plugged into the transaction.

```ruby
# config/transaction.rb
RedisClient = Redis.new # check official documentation for accepted params.
Transaction.configure do |config|
  config.redis = Redis.new # defaults to localhost
end
```

Redis client can also be assigned directly to a Transaction configuration
```ruby
Transaction.redis = RedisClient
```