**localDataStorage.safeget( keyName, [user scramble key] )**

This method retrieves the obfuscated value stored under _keyName_, and returns the original value and data type. (If an Array was stored then an Array would be returned back.) A [_user scramble key_](user-scramble-key) is optional. If omitted, the global scramble key will be transparently used.

The complement to this is [**safeset**](safeset).