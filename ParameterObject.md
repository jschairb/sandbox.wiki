This is a pattern from [Refactoring](http://refactoring.com/) that attempts to simplify object message parameters by condensing them into a single structure. This is especially useful for situations where there are a lot of parameters, many parameters have default arguments, or those parameters are in-flux during development. This is also an effective technique for adding additional parameters [[DecoupleElements]].

## Options Example

A particular implementation of this element can be used for additional options. Instead of replacing all arguments with a ParameterObject, group arguments that are similar as the final argument. My guideline is to split the groupings on parameters that indicate "what" a message is going to do from parameters that indicate "how" a message will do them.

Given this initial implementation:

```ruby
class FeatureTogglingCommand
  attr_accessor :device, :enabled, :feature, :logger, :runner

  COMMAND_TEMPLATE = %q{/usr/bin/features toggle -d %{device} -f %{feature} -e %{enabled} }
  DEFAULT_LOGGER   = Logger.new(STDOUT)
  DEFAULT_RUNNER   = ShellRunner

  def initialize(device, feature, enabled, logger = DEFAULT_LOGGER, runner = DEFAULT_RUNNER)
    self.device  = device
    self.enabled = enabled
    self.feature = feature
    self.logger  = logger
    self.runner  = runner
  end

  def command
    COMMAND_TEMPLATE % command_variables
  end

  def command_variables
    { device: device, feature: feature, enabled: enabled }
  end

  def toggle
    logger.debug(command)
    runner.run(command)
  end
end
```

The arguments `logger` and `runner` are at a different level than the previous 3. They signify "how" the feature toggling should work. These are prime candidates for an options parameter object. We can condense them down to a single argument, yet still provide defaults.

```ruby
class FeatureTogglingCommand
  def initialize(device, feature, enabled, options = {})
    self.device  = device
    self.enabled = enabled
    self.feature = feature

    self.logger  = options.delete(:logger) || DEFAULT_LOGGER
    self.runner  = options.delete(:runner) || DEFAULT_RUNNER
  end
end
```

This liberates our options for the future, if we wanted to add a `noop` option or something else that affects how the command gets run we have the mechanism to do so. We wouldn't need to change every caller because we would just add a default value.

## Further Reading

* [c2 Wiki - ParameterObject](http://c2.com/cgi/wiki?ParameterObject)
* [Refactoring Wiki - IntroduceParameterObject](http://www.refactoring.com/catalog/introduceParameterObject.html)