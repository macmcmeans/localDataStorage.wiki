**localDataStorage.forceset( keyName, value )**

This method stores _value_ under _keyName_, creating a new key if necessary, where the key prefix is prepended to _keyName_, but the [data type](Supported-Data-Types) is ignored.

Similar to the native localStorage.setItem method, key prefixing is nevertheless enforced. 

This will overwrite an existing _value_ for _keyName_. If this happens, the prior _value_ cannot be retrieved.

EXAMPLES:

* localData.forceset( 'lsAPI-key1', 'string data' )
* localData.forceset( 'lsAPI-key2', 99.44 )
* localData.forceset( 'lsAPI-key3', [1,3,5,7,9] )

The complement to this is [**forceget**](forceget).

(Key values stored by this method can also be retrieved using [get](get).)