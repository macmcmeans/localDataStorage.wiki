**localDataStorage.safeget( keyName, [user scramble key] )**

This method retrieves the obfuscated value stored under _keyName_, and returns the original value and data type. (If an Array was stored then an Array would be returned back.) A [_user scramble key_](user-scramble-key) is optional. If omitted, the [global scramble key](global-scramble-key) will be transparently used.

EXAMPLES:
* localDataStorage.safeget( 'safeKey1', [123456] )  -->  'obfuscated data here'
* localDataStorage.safeget( 'safeKey2', 'my secret scramble key' )  -->  99.97
* localDataStorage.safeget( 'safeKey3', 6977221 ) -->  Fri May 19 2017 10:04:17 GMT-0400 (Eastern Daylight Time)
* localDataStorage.safeget( 'safeKey4', {'a':['1']} ) -->  true

The complement to this is [**safeset**](safeset).