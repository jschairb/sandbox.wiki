A collection of other things I'm not sure how to classify.

## General

Keep method arity size less than 4. Once a method has 4 parameters, it's a good indication that your object is either abstracted at the wrong level or needs a [[ParameterObject]].

***

For the names of things used the noun form of a word. For example, a `#result` field should be `error`, `failure`, and `success`, not `errored`, `failed`, and `succeeded`.

***

Avoid accessing constants by name outside of the class they are defined in. Wrap constants in a class method. This makes testing easier because the wrapping method can be stubbed instead of having redefine or stub a constant. Additionally, it moves the [[Connascense]] to a weaker form.

```ruby
class Account
  INITIAL_BALANCE = 2_000

  def self.initial_balance
    INITIAL_BALANCE
  end

  def initial_balance
    self.class.initial_balance
  end
end
```

I show a class and instance method, but I'm really unsure about whether both or either are required. I think it depends on the situation, but often I'll do something like `expect(account.balance).to eq(Account.initial_balance)` because it feels 'off' to use the instance for the expected value. Also, if I would ever want to specify what the initial balance is I want to avoid having to instantiate a new object for it.

## Testing

Only stub methods on the object under test, even if that requires you to make a delegation method. This encourages better design by making it harder to mock/stub large amounts of messages.

***

Accessing constants in a test is an anti-pattern that exposes too much implementation. Wrap all constants in class methods for access.

***

When spec'ing messages that have branches, the top level of the `describe` block should only cover the items that are identical between both branches. Provide a separate `context` for each branch.

```ruby
describe "#execute!" do 
  it "executes the command" 

  context "when the result is successful" do 
    it "returns the result"
  end

  context "when the result is unsuccessful" do 
    it "raises an error"
  end
end
```

***
