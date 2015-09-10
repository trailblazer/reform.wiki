## Migration guide for new 2.0 semantics (optionally available since 1.2)

The official migration guide is here: http://trailblazerb.org/gems/reform/upgrading-guide.html

* Please rename all `:as` to `:from`.
* `:virtual` used to read from the model but did not write. This is now done via `writeable: false`.
* `:empty` is now `:virtual`. It doesn't read or write.
* Once you use `:virtual` or `:empty` with the new 1.2/2.0 semantics and updated _all of your application forms_, tell Reform to use new semantics and stop warning you about deprecations.

    ```ruby
    # config/initializers/reform.rb
    Reform::Form.reform_2_0!
    ```
