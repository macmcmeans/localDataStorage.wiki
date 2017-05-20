**localDataStorage.setscramblekey( value )**

This method sets the stored [global scramble key](global-scramble-key) to _value_. 

Note that scramble keys can be any value and of any [data type](Supported-Data-Types).

EXAMPLES:
* localData.setscramblekey( 'scrambled keys' )
* localData.setscramblekey( 99.97 )
* localData.setscramblekey( [1234] )
* localData.setscramblekey( {'a':['1']} )

The complement to this is [**getscramblekey**](getscramblekey).