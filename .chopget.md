**localDataStorage.chopget( keyName )**

This method retrieves the value stored under _keyName_ and then immediately removes _keyName_. The [data type](Supported-Data-Types) is returned intact, so if you set an Object, you'll get an Object back.

EXAMPLE:
* localData.chopget( 'key1' ) &nbsp; --> &nbsp; 'Belgian'
* localData.get( 'key1' ) &nbsp; --> &nbsp; undefined