**WIP**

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
    file_result = FilePlacement.execute(server, file)
    if file_result.successful?
      reboot_result = Commands::Reboot.execute(server)
      if reboot_result.successful?
        self.result  = :success
      else
        self.result  = :failure
      end
    else
      self.result  = :failure
    end
  else
    self.result  = :failure
  end
end
```

This method is a hot mess. There are multiple branches and each new action required adds complexity exponentially. It's difficult to determine what's happening and when. This approach isn't sustainable.

### Raising Exceptions

Another common approach would be to push the success or failure into the service objects by having them raise exceptions before capturing them to determine the overall result.

```ruby
class FileGeneration
  class FileCreationError < StandardError; end

  def create
    file = File.open(file_name, 'w') { |f| f.write << content }
    raise FileCreationError unless File.exists?(file)
  end
end

class FileProvisioning
  attr_accessor :server

  PROVISIONING_ERRORS = [
    FileGeneration::FileError,
    FilePlacement::CommunicationError,
    Commands::ServerError
  ]

  def provision
    FileGeneration.create(server, type)
    FilePlacement.execute(server, file)
    Commands::Reboot.execute(server)
    self.result = :success
  rescue *PROVISIONING_ERRORS => error
    self.result = :failure
  end
end
```

This is an improvement of sorts, however, [[AvoidExceptionsAsFlowControl]]. Additionally, this approach breaks the [[Open/Closed Principle]] and [[ConventionOverConfiguration]] since adding an action requires adding the implementing service object as well as specifying each error it could legitimately raise.

### Transcript & Observer

The next approach that I gave some consideration to was use an existing [[Transcript]] class with an [[Observer]] to accumulate the results and raise a single focused error. The transcript was a pre-existing construct that I was using to record specific events. The structure is pretty basic, it simply wraps an array using [[WrapPrimitiveTypes]]. The transcript is passed to the service objects who add entries:

```ruby
class FileProvisioning
  def transcript
    @transcript ||= Transcript.new
  end

  def provision
    FileGeneration.create(server, type, transcript)
    FilePlacement.execute(server, file, transcript)
    Commands::Reboot.execute(server, transcript)
    self.result = :success
  rescue TranscriptObserver::FailureError => error
    self.result = transcript.result
  rescue => error
    self.result = :error
    raise error
  end
end
```

### Throw/Catch

It was at this point I ran across [Throw, Catch, Raise, Rescue… I’m so confused!](http://rubylearning.com/blog/2011/07/12/throw-catch-raise-rescue-im-so-confused/), an article detailing usage of `throw`/`catch` blocks. On the surface, this seemed like a great approach. The described purpose of these constructs was to halt execution of a deeply nested execution loop. I started by switching the observer from raising an error to throwing a `:halt` symbol. My spiked implementation looked like this:

```ruby
class FileProvisioning
  def provision
    failed_result = catch(:halt) {
      FileGeneration.create(server, type, transcript)
      FilePlacement.execute(server, file, transcript)
      Commands::Reboot.execute(server, transcript)
    }
  rescue => error
    self.result = :error
    raise error
  end
```

This approach felt like an improvement on the various raises, but it still felt like using exceptions for flow control. I read all the warnings about not using `throw`/`catch`, but I really felt this was the intended purpose of the mechanism. Using `throw`/`catch` would ensure that I stopped execution as soon as possible and could even return failed execution context. But if using exceptions is considered a crude GOTO statement, `throw`/`catch` could be considered an elegant GOTO statement. Potential problems include the catching class differing from the throwing class.

### Lambda-based Iterated Accumulator

My final approach ended up being a bit of a conglomeration of several approaches. It provides a flexible foundation for expansion, but begins simply.

There's room for improvement, however.
