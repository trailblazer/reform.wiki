# 1.2

* Please rename all `:as` to `:from`.
* `:virtual` used to read from the model but did not write. This is now done via `writeable: false`.
* `:empty` is now `:virtual`. It doesn't read or write.
* When you use `:virtual` or `:empty` with the new 1.2/2.0 semantics, tell Reform to stop warning you about deprecations.

    ```ruby
    Reform::Form.reform_2_0!
    ```

* This is how it works now.
    <a href="http://s886.photobucket.com/user/bethesk/media/reform_zps7da0db81.jpg.html" target="_blank"><img src="http://i886.photobucket.com/albums/ac67/bethesk/reform_zps7da0db81.jpg" border="0" alt=" photo reform_zps7da0db81.jpg"/></a>