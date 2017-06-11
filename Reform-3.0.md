## Remove `Twin` inheritance

Remove `Form < Disposable::Twin` and provide property API manually. Instead, maintain a reference to the twin (composition). This will allow to have real `Twin`s throughout your app, which can also be used in forms. This will **visibly separate data mapping and validation**.

