The **global scramble key** is used to obscure the plain value of a key, the same way a [user scramble key](User-Scramble-Key) does.

The **global scramble key** can be any value and any of the [various supported types](Supported-Data-Types). It can be accessed via the [setscramblekey](setscramblekey) / [getscramblekey](getscramblekey) methods.

This is handy when there's no need to set scramble keys for individual read and write operations.