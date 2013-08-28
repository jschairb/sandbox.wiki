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
