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
