A collection of other things I'm not sure how to classify.

## General

Keep method arity size less than 4. Once a method has 4 parameters, it's a good indication that your object is either extracted at the wrong level or needs a [[ParameterObject]].

***

## Testing

Only stub methods on the object under test, even if that requires you to make a delegation method. This encourages better design by making it harder to mock/stub large amounts of messages.

***

