Unlike the HTML5 localStorage API that stores only strings, [localDataStorage](https://github.com/macmcmeans/localDataStorage/wiki) lets you transparently work with five of the eight existing JavasScript data types seamlessly, without conversion. This includes four of the primitive values (_Boolean_, _Null_, _Number_ and _String_), as well as _Objects_.

**Boolean type**<br>
Boolean represents a logical entity and can have two values: true or false.

**Null type**<br>
The Null type has exactly one value: null. It is often confused for, but is not the same as, the Undefined type. You might look at it like this: a variable set to **null** is _absent any value_ (but it **is** set), whereas a variable that is **undefined** is _non-initialized_. These are similar, sometimes overlapping, but not identical notions. For example, attempts to retrieve a non-existing key in the native localStorage API return _null_, which is slightly misleading. In localDataStorage, calling a non-existing key always returns _undefined_ because the key is not present and obviously has no value set.

**Number type**<br>
Technically, there is only one number type: the double-precision 64-bit binary format IEEE 754 value (number between -(2<sup>53</sup> -1) and 2<sup>53</sup> -1). Be that as it may, localDataStorage lets you read/write/test the pseudo-types of **Float** and **Integer** (both of them Numbers) as if they were bonafide primitives.

**String type**<br>
String type is used to represent textual data.

**Object type**<br>
Unlike primitives, Objects can be seen as a collection of properties. This includes Arrays and Dates. Along with primitives, the ability to use an Object to set a scramble key, or to set a key value, makes localDataStorage extremely robust. 

_**Thus, a key's value can be any of the following "types": Array, Boolean, Date, Float, Integer, Null, Object or String.**_

Note: the native _Symbol_, _Undefined_ and _BigInt_ types are not supported.