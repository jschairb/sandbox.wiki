## 121 Testing Blocks



***

## 106 Class Accessors

```ruby
class Operation
  class << self
    attr_accessor :logger
  end
end

Operation.logger = Logger.new(STDOUT)
```

**or**

```ruby
class Operation
  def self.logger
    @logger
  end

  def self.logger=(logger)
    @logger = logger
  end
end

Operation.logger = Logger.new(STDOUT)
```

***

### 038 Caller-Specified Callback

A technique for allowing the caller to specify behavior within a method. 

```ruby
DEFAULT_STRATEGY = ->(error) { raise }

def do_request(method, uri, data = nil, &strategy)
  strategy ||= DEFAULT_STRATEGY
  response = connection.send(method, uri, data)
rescue => error
  strategy.call(error)
end

do_request(:get, uri, nil) { "N/A" }

do_request(:get, uri, nil) do |error|
  raise CustomError, error.message
end
```

This implementation can be found in `#fetch`.

## 006 Forwardable

A technique for composing

```ruby
class Operation
  extend Forwardable
  def_delegators :runner, :run
end
```
The target for delegation can be anything that could be eval'd such as `'@runner.connection'`.

```ruby
class Operation
  extend Forwardable
  # The singular version of #def_delegator sets up an alias for the method.
  def_delegator :runner, :configuration, :config
end
```

***