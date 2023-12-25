The **global scramble key** is used to obscure the plain value of a key, the same way a [user scramble key](User-Scramble-Key) does.

The **global scramble key** can be any value and any of the [various supported types](Supported-Data-Types). It can be accessed via the [setscramblekey](setscramblekey) / [getscramblekey](getscramblekey) methods.

This scramble key can be handy for use across an entire project, for example, when the requirement does not include the need to set scramble keys for individual read and write operations. It applies equally to disk-based localStorage keys as well as [Memory Keys](Memory-Keys).

The default **global scramble key** is the [BigInt](Supported-Data-Types) _123456789n_.