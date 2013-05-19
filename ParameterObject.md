This is a pattern from [Refactoring](http://refactoring.com/) that attempts to simplify object message parameters by condensing them into a single structure. This is especially useful for situations where there are a lot of parameters or those parameters are in-flux during development.

## Options Example

A situation I've experience where this helps is by making the final argument an #options# argument.

## Further Reading

* [c2 Wiki - ParameterObject](http://c2.com/cgi/wiki?ParameterObject)
* [Refactoring Wiki - IntroduceParameterObject](http://www.refactoring.com/catalog/introduceParameterObject.html)