## Language Basics

### Atom

The most basic type of ref:

```clojure
(atom initial-state)
(def symbol initial-value)
(def visitors (atom #{}))
```

### Ref

#### To see a ref

```clojure
(deref users)
@users
```

### Set

Like an array.

```clojure
#{}
```

### REPL

* `*1`, `*2`, & `*3` - the results of the last 3 expressions
* `*e` - holds the last exception
* `pst` - prints the stacktrace
* `load-file` - loads a file in repl, can be relative or absolute path

## Resources

* [Maintaining State In Clojure](https://github.com/oubiwann/maintaining-state-in-clojure)
* [Programming Clojure, 2nd ed.](http://pragprog.com/book/shcloj2/programming-clojure)