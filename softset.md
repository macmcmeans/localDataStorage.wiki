**localDataStorage.softset( keyName, value )**

This method stores _value_ under _keyName_, but will not overwrite an existing value. In other words, this can only create a new (and unobfuscated) key, and will ignore all existing ones.

EXAMPLES:
* localData.set( 'key2', 1200.0047 )
* localData.softset( 'key2', 'test' )
* localData.get( 'key2' ) &nbsp; --> &nbsp; 1200.0047
