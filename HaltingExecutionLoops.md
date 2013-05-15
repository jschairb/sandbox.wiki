## Situation

A group of commands need to executed sequentially and should halt execution after the 1st failure.

### Transcript & Observer

### Throw/Catch

```ruby
def execute
end
```

#### Pros

* Quickly halts execution at the proper point

#### Cons

* Essentially a structured GOTO statement
* Could cause confusion that throws are not in the same file as catches

### Lambda Accumulator
