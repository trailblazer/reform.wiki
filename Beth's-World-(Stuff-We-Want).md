* `property :getter` should be considered in `Form#new` when populating from the model - this saves from using an intermediant object and provides a place to "implement" form-specific scopes and queries.
* `:readonly`/`writeable: false` to not even read a submitted value in `validate` (`:virtual` still assigns the value to the form, but doesn't write it).
* Make `:empty`, `:virtual` etc better understandable. It confuses us.
* Swap `property` and `:as` back around (Beth: I will have a look at the code to see if I can do a quick PR, but pact takes up pretty much all of my spare dev time)
* Allow manual return mappings to the model without having to do a dirty override of `sync` - overrideable `post_sync` method or some other way to achieve this goal. `:setter` might work.
* The option for embedding a contract inside another contract should be :contract not :form

```ruby
class SomeContract < Reform::Contract

  property :child, contract: ChildContract
        
end
```

* Readonly, writeonly, virtual

<a href="http://s886.photobucket.com/user/bethesk/media/reform_zps7da0db81.jpg.html" target="_blank"><img src="http://i886.photobucket.com/albums/ac67/bethesk/reform_zps7da0db81.jpg" border="0" alt=" photo reform_zps7da0db81.jpg"/></a>

