**localDataStorage.get( keyName )**

This method retrieves the value stored under _keyName_. The data type is returned intact (in contrast to localStorage, where each key's value is always returned as a string), so if you set a Boolean, you'll get a Boolean back.

The complement to this is [**set**](set).