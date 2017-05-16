Returns total bytes used by both the key's name and the key's data, in the domain. If a key is specified, returns data for that key alone. If no key is specified, returns data for the entire prefixed domain. Storage requirements for [embedded flags](embedded flags) are not considered, just the raw data.

**localData.bytes( 'key1' )**
_show storage used by the key name and the key value_

**localData.bytes()**
_show storage used by all key names and their values_

