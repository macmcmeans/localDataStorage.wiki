**localDataStorage.forceget( keyName )**

This method retrieves the value stored under _keyName_. The [data type](Supported-Data-Types) is ignored.

Similar to the native localStorage.getItem method, key prefixing is nevertheless enforced. 

EXAMPLES:

* localData.forceget( 'lsAPI-key1' ) &nbsp; --> &nbsp; 'string data'
* localData.forceget( 'lsAPI-key2' ) &nbsp; --> &nbsp; '99.44'
* localData.forceget( 'lsAPI-key3' ) &nbsp; --> &nbsp; '[1,3,5,7,9]'

The complement to this is [**forceset**](forceset).