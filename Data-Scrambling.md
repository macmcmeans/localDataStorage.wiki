Since the data held in localStorage is always viewable, you may opt to obscure key values by lightly scrambling the contents. This is not encryption, merely obfuscation, and is easily implemented by using a global scramble key. Alternatively, you may set a user scramble key when placing data into the store. The difference between plain and scrambled data is shown below.

EXAMPLES:

_Setting the key normally_<br>
localData.set( 'safeKey2', 99.97 )<br>
👉 Inspecting safeKey2 shows that the key value is stored as **99.97**.

<br>

_Setting the key using the default global scramble key_<br>
localData.safeset( 'safeKey2', 99.97 )<br>
👉 Inspecting safeKey2 shows that **99.97** is stored as **ßЭȲĂߩ**.

<br>

_Setting the key with a user scramble key_<br>
localData.safeset( 'safeKey2', 99.97, 'secret-user-key' )<br>
👉 Inspecting safeKey2 shows that **99.97** is stored as **ó̡ƿÂґ**.