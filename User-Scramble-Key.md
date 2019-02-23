A **user scramble key** is used to obscure the plain value of a key, and must be explicitly set with each method requiring it. Optionally, the [global scramble key](global-scramble-key) will be used in data obfuscation methods where the **user scramble key** is not explicitly declared.

While key values are typically stored and retrieved as strings in localStorage, with localDataStorage a key value can be one of eight [types](Supported-Data-Types). Likewise, a **user scramble key** can be an Array, Boolean, Date, Float, Integer, Null, Object or... a typical String type..

**User scramble keys** are neither stored nor recorded, while the [global scramble key](global-scramble-key) is accessible and stored in the API.

Any key's value that was obfuscated with a scramble key can only be retrieved using the same key, and if forgotten, cannot successfully be retrieved at all.