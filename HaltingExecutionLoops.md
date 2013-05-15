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

### If/Else Statements

An inexperienced approach to this problem would be to capture the result of each action, evaluate the result, and determine the next course of action. Perhaps:

```ruby
def provision
  file = FileGeneration.create(server, type)
  if file.successful?
    result = FilePlacement.execute(server, file)
    if result.successful?
      reboot_result = Commands::Reboot.execute(server)
      if reboot_result.successful?
        self.result  = :success
        self.message = "Server was rebooted successfully."
      else
        self.result  = :failure
        self.message = "Server could not be rebooted."
      end
    else
      self.result  = :failure
      self.message = "File could not be placed on the server."
    end
  else
    self.result  = :failure
    self.message = "File could not be generated."
  end
end
```

This method is a complex mess. There are multiple branches and each new action required adds complexity exponentially.

### Raising Exceptions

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