## 122 Testing Blocks With RSpec

There are some special matchers for yielding blocks in RSpec. The most simple:

```ruby
class Operation
  def perform(device, &block)
    yield
  end
end

it "yields control to a block" do 
  expect { |probe| 
    operation.perform(device, &probe)
  }.to yield_control
end
```

You can specify what is yielded by using `#yield_with_args`. Additionally, if you want to ensure that multiple items are yielded you can use `#yield_successive_args`.

## 121 Testing Blocks

Given the implementation for [Episode 38](https://github.com/jschairb/sandbox/wiki/RubyTapas#038-caller-specified-callback).

```ruby
it "yields an error" do 
  yielded = :unyielded
  do_request(method, uri, nil) do |error|
    yielded = error
  end
  expect(yielded).to be_a(CustomError)
end
```

This also works if it yields multiple items

```ruby
let(:my_hash) { { foo: :bar } }
it "yields the key and value" do 
  yielded = []
  my_hash.each do |key, value|
    yielded << [key, value]
  end
  expect(yielded).to include([:foo, :bar])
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

## 038 Caller-Specified Callback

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