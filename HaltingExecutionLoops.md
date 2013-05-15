## Situation

A group of commands needs to be executed sequentially and should halt execution after the 1st failure. For example, much of the work that I do requires manipulating state on remote devices via http/cli interfaces. I normally wrap these state manipulations in [[ServiceObjects]]. Given that we want to [[FailFast]] I need to ensure that I stop execution after the first failure instead of continuing on, thereby creating more havoc. In some cases, raising an exception might be the right thing to do, but given a stochastic environment, failures are not a unique condition.

For these notes I'm going to use an example of a class that generates a simple file, places it on a remote server, and then reboots the server. A simple implementation without an failure-checking would look something like this:

```ruby
class FileProvisioning
  attr_accessor :server

  def provision
    FileGeneration.create(server, type)
    FilePlacement.execute(server, file)
    Commands::Reboot.execute(server)
  end
end
```

If the file cannot be generated, the operation cannot continue. Similarly, if the the process cannot place the file on the server, that's also a problem. If either of these actions fail, the process should terminate and a descriptive response/message should be returned.

### First Thoughts

I think I might have handled this in the past via a complex set of `if`/`else` statements or possibly through raising exceptions but each of those approaches is incorrect. The `if`/`else` approach increases code complexity by introducing multiple branches within a method. If an execution loop could possibly return something other than a success or failure, the complexity begins to grow exponentially.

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
