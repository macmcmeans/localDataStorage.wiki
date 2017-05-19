**localDataStorage.get( keyName )**

This method retrieves the value stored under _keyName_. The data type is returned intact (in contrast to localStorage, where each key's value is always returned as a string), so if you set a Boolean, you'll get a Boolean back.

EXAMPLES:
* localData.get( 'key1' )  -->  'Belgian'
* localData.get( 'key2' )  -->  1200.0047
* localData.get( 'key3' )  -->  true
* localData.get( 'key4' )  -->  Object {RSK: Array(5)}
* localData.get( 'key5' )  -->  null

The complement to this is [**set**](set).