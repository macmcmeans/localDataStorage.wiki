**localDataStorage.hasval( value )**

Boolean check whether _value_ exists. Both the _value_ and the [data type](Supported-Data-Types) must match to return true.

EXAMPLE:
* localData.hasval( 1200.0047 ) &nbsp; --> &nbsp; true
* localData.hasval( '1200.0047' ) &nbsp; --> &nbsp; false


To determine if a certain key exists in the store, use [**haskey**](haskey).