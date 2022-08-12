Unlike the HTML5 localStorage API that only handles strings, [localDataStorage](https://github.com/macmcmeans/localDataStorage/wiki) lets you seamlessly work with six of the eight existing JavasScript data types. This includes five of the primitive values (_BigInt_, _Boolean_, _null_, _Number_ and _String_), as well as _Objects_.

**Boolean type**<br>
A **Boolean** represents a logical entity and can have two values: true or false.

**Null type**<br>
The **null** type has exactly one value: null. It is often confused for, but is not the same as, the undefined type. You might look at it like this: a variable set to null is _absent any value_ (but it is set nevertheless), whereas a variable that is _undefined_ is _non-initialized_. These are similar, sometimes overlapping notions, but they are not identical. For example, attempts to retrieve a non-existing key in the native localStorage API return _null_, which is slightly misleading (as if the key were present). In localDataStorage, calling a non-existing key always returns _undefined_ because the key is not in the store and obviously cannot have a value.

**Number type**<br>
Technically, there is only one number type: the double-precision 64-bit binary format IEEE 754 value (number between -(2<sup>53</sup> -1) and 2<sup>53</sup> -1). Be that as it may, localDataStorage lets you read/write/test the pseudo-types of **Float** and **Integer** (both of them Numbers) as if they were bonafide primitives. The distinction between the two is quite arbitrary. Integers contain no decimal points while floats do, even if they represent the same value, for example, _50_ or _50.00_.

**BigInt type**<br>
This is a numeric data type that can represent integers in the arbitrary precision format.

**String type**<br>
This type represents textual data.

**Object type**<br>
Unlike primitives, **Objects** can be seen as a collection of properties. This includes **Arrays** and **Dates**. Along with primitives, the ability to use an Object to set a scramble key, or to set a key value, makes localDataStorage extremely robust. 

_**Thus, a key's value can be any of the following nine "types": Array, BigInt, Boolean, Date, Float, Integer, null, Object or String.**_

Keeping track of a key's data type incurs a small cost in terms of [storage overhead](Storage-Overhead).

📝 NOTE: The _Symbol_ and _undefined_ types are not supported.