## Dry Validation
Also remember that dry's error message API is:

`messages` (return both errors and hints)
`errors` (return just errors)
`hints` (return just hints)

### Full Messages

Remember that when validating a nested form via reform Dry doesn't know that it's nested and won't return a the complete attribute name.

```ruby
{ 
  name:   ["name must be filled", "must be string"],
  nested: { 
    another: ["nested another must be filled"] 
  } 
}
```

### Messages
```ruby
{ 
  name:   ["must be filled"],
  nested: { 
    another: ["must be filled"] 
  } 
}
```

## AMV

```ruby
errors.messages
errors.full_messages
```

### Full Messages
This simply returns a unique array of messages
```ruby
["Name can't be blank", "Nested Another can't be blank"]
```

### Messages
Essentially the same as dry-v though no concept of hints.

```ruby
{ 
  name:   ["can't be blank"],
  nested: { 
    another: ["can't be blank"] 
  } 
}
```

# rails 5 AM errors API includes a description designed for APIs:
```ruby
user.errors.details
=> {:email=>[{:error=>:blank}]}
```