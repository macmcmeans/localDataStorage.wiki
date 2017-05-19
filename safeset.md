**localDataStorage.safeset( keyName, value, [user scramble key] )**

This method stores _value_ under _keyName_, where the key prefix is prepended to _keyName_, and _value_ is stored obfuscated. A [_user scramble key_](user-scramble-key) is optional. If omitted, the [global scramble key](global-scramble-key) will be used.

While _value_ is obscured, it is not encrypted. This means, for example, that a _value_ is not padded to a certain amount to disguise its true length.

The complement to this is [**safeget**](safeget).