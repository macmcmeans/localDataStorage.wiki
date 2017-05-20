**localDataStorage.get( keyName )**

This method retrieves the value stored under _keyName_. The [data type](Supported-Data-Types) is returned intact (in contrast to localStorage, where each key's value is always returned as a string), so if you set a Boolean, you'll get a Boolean back.

EXAMPLES:
* localData.get( 'key1' ) &nbsp; --> &nbsp; 'Belgian'
* localData.get( 'key2' ) &nbsp; --> &nbsp; 1200.0047
* localData.get( 'key3' ) &nbsp; --> &nbsp; true
* localData.get( 'key4' ) &nbsp; --> &nbsp; Object {RSK: Array(5)}
* localData.get( 'key5' ) &nbsp; --> &nbsp; 'null data'

The complement to this is [**set**](set).