**localDataStorage.safeset( keyName, value, [user scramble key] )**

This method stores _value_ under _keyName_, where the key prefix is prepended to _keyName_, and _value_ is stored obfuscated. A _user scramble key_ is optional. If omitted, the global scramble key will be used.

While _value_ is obscured, it is not encrypted.

The complement to this is [**safeget**](safeget).