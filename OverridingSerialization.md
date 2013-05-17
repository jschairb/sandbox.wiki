## Situation

The default serialization methods on a Ruby object do not include the proper attributes/methods. These objects are normally returned as resource representations in an API. `ActiveModel`-derived classes have "built-in" functionality to be easily overridden. Sometimes this functionality needs to be added from scratch.

[[OverridingSerialization]] is a technique that uses [[EmulateEstablishedInterfaces]] to provide `to_format` type behavior for Ruby objects.

**NOTE:** For the purpose of this entry `to_format` represents the call to which desired format is required, `to_json` or `to_xml`, for example.

## Adding Simple Format Serialization

Some objects, like [[DataObjects]] will not have complex serialization requirements. The simplest thing is to collect the necessary attributes in a hash and then call `to_format` on that hash. For example:

```ruby
class Song
  attr_accessor :album, :artist, :title

  def initialize(album, artist, title)
    self.album  = album
    self.artist = artist
    self.title  = title
  end
end
```

To add a JSON format for this object, collect the necessary attributes in an `attributes` hash and then call `to_json` on that hash.

```ruby
class Song
  def attributes
    { album: album, artist: artist, title: title }
  end

  def to_json
    attributes.to_json
  end
end
```

This is a pretty reliable but isn't a good choice where there needs to be different attributes based upon the context which the `to_format` is called.  Additionally, adding new formats requires a new method for each object that serializes itself, although you could metaprogram the additional formats. If you're going to add a new format, ensure that the `to_format` method gets written on `Hash`.


