Since the data held in localStorage is always viewable, you may opt to obscure key values using lightweight **data scrambling**. This is not encryption, merely obfuscation, and is easily implemented using a [global scramble key](https://github.com/macmcmeans/localDataStorage/wiki/Global-Scramble-Key). Alternatively, for higher protection you may set a [user scramble key](https://github.com/macmcmeans/localDataStorage/wiki/User-Scramble-Key) on a per key basis when placing data into the store.

While not technically encryption, data scrambling is however quite robust. As such, there is no way to retrieve the original value from a key that's been scrambled in the event the scramble key become lost or forgotten. The difference between plain and scrambled data is shown below.

EXAMPLES:

_Setting the key normally_<br>
● localData.set( 'safeKey2', 99.97 )<br>
👉 Inspecting safeKey2 shows that the key value is stored as **99.97**.

<br>

_Setting the key using the global scramble key (internal default is 123456789)_<br>
● localData.safeset( 'safeKey2', 99.97 )<br>
👉 Inspecting safeKey2 shows that **99.97** is stored as **ßЭȲĂߩ**.

<br>

_Setting the key with an explicit user scramble key_<br>
● localData.safeset( 'safeKey2', 99.97, 'secret-user-key' )<br>
👉 Inspecting safeKey2 shows that **99.97** is stored as **ó̡ƿÂґ**.

