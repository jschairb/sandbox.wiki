A collection of other things I'm not sure how to classify.

## General

Keep method arity size less than 4. Once a method has 4 parameters, it's a good indication that your object is either abstracted at the wrong level or needs a [[ParameterObject]].

***

For the names of things used the noun form of a word. For example, a `#result` field should be `error`, `failure`, and `success`, not `errored`, `failed`, and `succeeded`.

***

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
