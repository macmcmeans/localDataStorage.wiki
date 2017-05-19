A **user scramble key** is an object used to obscure the plain value of a key.

While key values are usually stored and retrieved as strings, with localDataStorage a key value can also be an Array, Boolean, Date, Float, Integer or Object. Likewise, a **user scramble key** can be an Array, Boolean, Date, Float, Integer, Object or... a typical String.

**User scramble keys** are not stored or recorded, while the [global scramble key](global-scramble-key) is stored and accessible.

Any key's value obscured with a **user scramble key** can only be retrieved using the same key, and if forgotten, cannot successfully be retrieved at all.