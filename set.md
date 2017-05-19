**localDataStorage.set( keyName, value )**

This method stores _value_ under _keyName_, where the key prefix is prepended to _keyName_. Data types are preserved and returned when retrieved.

EXAMPLES:

localDataStorage.set( 'key1', 'test data' )
localDataStorage.set( 'key1', 1200.0047 )
localDataStorage.set( 'key1', [1,2,3,6,9,12] )

The complement to this is [**get**](get).