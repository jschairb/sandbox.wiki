## Backed By Struct

This technique is probably more useful for dynamic situations.

```ruby
class Server < Struct.new(:hostname, :ip_address)
end
```

## Further Reading

* [Ruby Idioms - Constructors with Struct](http://blog.envylabs.com/post/33891878052/ruby-idioms-constructors-with-structs#_=_)