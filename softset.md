**localDataStorage.softset( keyName, value )**

This method stores _value_ under _keyName_, but will not overwrite an existing value. In other words, this can only create a new key, and will ignore an existing one.

EXAMPLES:
* localData.set( 'key2', 1200.0047 )
* localData.softset( 'key2', 'test' )
* localData.get( 'key2' ) &nbsp; --> &nbsp; 1200.0047
