**localDataStorage.set( keyName, value )**

This method stores _value_ under _keyName_, creating a new key if necessary, where the key prefix is prepended to _keyName_. [Data types](Supported-Data-Types) are preserved and returned when retrieved.

This will overwrite an existing _value_ for _keyName_. If this happens, the prior _value_ cannot be retrieved.

EXAMPLES:

* localData.set( 'key1', 'Belgian' )
* localData.set( 'key2', 1200.0047 )
* localData.set( 'key3', true )
* localData.set( 'key4', { 'RSK' : [1,3,5,7,9] } )
* localData.set( 'key5', null )
* localData.set( 'key5', 'null data' )

The complement to this is [**get**](get).

Key values stored by this method can also be retrieved using [forceget](forceget).