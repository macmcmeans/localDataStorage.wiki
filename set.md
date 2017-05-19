**localDataStorage.set( keyName, value )**

This method stores _value_ under _keyName_, where the key prefix is prepended to _keyName_. Data types are preserved and returned when retrieved.

EXAMPLES:

* localDataStorage.set( 'key1', 'Belgian' )
* localDataStorage.set( 'key1', 1200.0047 )
* localDataStorage.set( 'key1', true )
* localDataStorage.set( 'key1', { 'RSK' : [1,3,5,7,9] } )
* localDataStorage.set( 'key1', null )

The complement to this is [**get**](get).