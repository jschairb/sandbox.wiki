This is a pattern from [Refactoring](http://refactoring.com/) that attempts to simplify object message parameters by condensing them into a single structure. This is especially useful for situations where there are a lot of parameters, many parameters have default arguments, or those parameters are in-flux during development. This is also an effective technique for adding additional parameters [[DecoupleElements]].

## Options Example

A particular implementation of this element can be used for additional options. Instead of replacing all arguments with a ParameterObject, group arguments that are similar as the final argument. My guideline is to split the groupings on parameters that indicate "what" a message is going to do from parameters that indicate "how" a message will do them.

Given this initial implementation:

## Further Reading

* [c2 Wiki - ParameterObject](http://c2.com/cgi/wiki?ParameterObject)
* [Refactoring Wiki - IntroduceParameterObject](http://www.refactoring.com/catalog/introduceParameterObject.html)