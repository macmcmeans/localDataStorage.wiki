**localDataStorage.safeget( keyName, [user scramble key] )**

This method retrieves the obfuscated value stored under _keyName_, and returns the original value and [data type](Supported-Data-Types). (If an Array was stored then an Array would be returned back.) A [_user scramble key_](user-scramble-key) is optional. If omitted, the [global scramble key](global-scramble-key) will be transparently used.

EXAMPLES:
* localData.safeget( 'safeKey1', [123456] ) &nbsp; --> &nbsp; 'obfuscated data here'
* localData.safeget( 'safeKey2', 'my secret scramble key' ) &nbsp; --> &nbsp; 99.97
* localData.safeget( 'safeKey3', 6977221 ) &nbsp; --> &nbsp; Fri May 19 2017 10:04:17 GMT-0400 (Eastern Daylight Time)
* localData.safeget( 'safeKey4', {'a':['1']} ) &nbsp; --> &nbsp; true

The complement to this is [**safeset**](safeset).