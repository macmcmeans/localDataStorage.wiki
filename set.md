**localDataStorage.set( keyName, value )**

This method stores _value_ under _keyName_, where the key prefix is prepended to _keyName_. Data types are preserved and returned when retrieved.

EXAMPLES:

* localData.set( 'key1', 'Belgian' )
* localData.set( 'key2', 1200.0047 )
* localData.set( 'key3', true )
* localData.set( 'key4', { 'RSK' : [1,3,5,7,9] } )
* localData.set( 'key5', null )

The complement to this is [**get**](get).