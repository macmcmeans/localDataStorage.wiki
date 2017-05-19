**localDataStorage.setscramblekey( value )**

This method sets the stored [global scramble key](global-scramble-key) to _value_. 

Note that scramble keys can be any value and of any data type.

EXAMPLES:
* localDataStorage.setscramblekey( 'scrambled keys' )
* localDataStorage.setscramblekey( 99.97 )
* localDataStorage.setscramblekey( [1234] )
* localDataStorage.setscramblekey( {'a':['1']} )

The complement to this is [**getscramblekey**](get-scramble-key).