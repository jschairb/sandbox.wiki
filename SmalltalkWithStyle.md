**WIP**

This book was recommended to me by Wim Guerden in 2005 when I first began programming in Ruby. It is part style guide, part patterns and full of everyday wisdom in structuring methods. These guidelines that will establish or reinforce good design habits in your OO code. Even though the examples are in Smalltalk, they are simple enough that you could infer a translation to Ruby or Python rather easily. There are only a couple of Smalltalk-specific guidelines such as finicky-behavior between implementations.

Looking at publishing dates, it seems likely that Smalltalk With Style influenced many of the leading OO designers of the early 2000's. I don't think it's a stretch to say that [[SmalltalkBestPracticePatterns]] was influenced by this. While there are more definitive volumes on OO design, I would recommend this book to anyone that wants further context behind OO design conventional wisdom.

Here are my annotations/notes I took while reading:

> **Guideline 7: Avoid naming a class that implies anything about its implementation structure.**
>
> When choosing a class name, the proper level of abstraction conveys information that is useful to a reader of an object-oriented program. The name should not imply antying about the implementation of the class. Using a physical name as opposed to a logical name may restrict future modifications of the class and limit its reuse.
> pg. 5 

***

## Semantic vs. Typed Variable Names

There are 2 types of variable names: **semantic** and **typed**. They may be mixed within a method. The authors think it is common to used type variable names for parameter names, but semantic names for instance or temporary variables. _(I'm not sure I agree, I think typed variable names are really only valid when the type is required.)_

### Semantic 

Semantic variable names provide context to the reader on how the variable should be used. A semantic name is more flexible but beware of changing the type of response this variable returns. Choosing a semantically correct name is hard. _<insert joke about hard problems in computing>_ The authors recommend using semantic variable names as often as possible.

### Typed

Typed variable names provide information regarding their type to the user. The names are more restrictive, but allow for more assumptions to be made. An assumption that cannot be made, however, is that the [[LiskovSubstitutionPrinciple]] may be applied here. If a variable is named `people_array`, it is unknown what methods an object must implement in order to be used in place of an array.

***

> **Guideline 11: Use predicate clauses or adjectives for Boolean objects or states. Do not use predicate clauses for non-Boolean states.**

```ruby
class Face
  # GOOD: eye opening has a binary state
  def eyes_open?
    @eyes_open # true if the eyes are open
  end

  # BAD: expression is not binary, this name would be good as
  #      a method that queries the expression for 'happy'
  def is_happy?
    @is_happy # true if the expression on the face is happy
  end
end
```

It's important to remember this is about stored state, not what is a valid method name. `is_happy?` would be an acceptable name for a method, but not for as a name for a state.

***

> **Guideline 13: Use imperative verbs and phrases for methods which perform an action.**

This one is double-plus good.

```ruby
# GOOD
dog = Dog.new
dog.sit
dog.lie_down
dog.play_dead

# BAD
face = Face.new
face.surprised # message to make facial expression of surprise
```

***

> **Guideline 16: Avoid parameter type or name in the method name if you are using typed parameter names**

This reduces duplication of name for the reader. There is less noise.

```ruby
class Face
  # GOOD
  def change_to(expression)
  end

  # BAD
  def change_expression_to(expression)
  end
end
```