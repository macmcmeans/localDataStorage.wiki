Since the data held in localStorage is always viewable, you may opt to obscure key values using lightweight __data scrambling__. This is not encryption, merely obfuscation, and is easily implemented using a [global scramble key](Global-Scramble-Key). Alternatively, for higher protection you may set a [user scramble key](User-Scramble-Key) on a per key basis when placing sensitive data into storage.

While not technically encrypted, __scrambled data__ is still quite robust, and is designed to be secure against guessing and arbitrary reconstruction. As such, there is no way to retrieve the original value from a key that's been scrambled in the event the scramble key is lost or forgotten. Likewise, it is impossible to get the original value from a key that's been scrambled and subsequently [renamed](.rename).

Obfuscated data is created via an internal combination of [xor](.xorstring) and [shuffling](.shufflestring) operations. The difference between plain and obfuscated data is shown below.

EXAMPLES:

_Setting the key normally_<br>
● localData.set( 'safeKey2', 99.97 )<br>
👉 Inspecting safeKey2 shows that the key value is stored as **99.97**.

<br>

_Setting the key using the global scramble key (internal default is 123456789n)_<br>
● localData.safeset( 'safeKey2', 99.97 )<br>
👉 Inspecting safeKey2 shows that **99.97** is stored as **vBk\x8E©pt~Îōز**.

<br>

_Setting the key with an explicit user scramble key_<br>
● localData.safeset( 'safeKey2', 99.97, 'secret-user-key' )<br>
👉 Inspecting safeKey2 shows that **99.97** is stored as **૒͑<ұ߈ுܥ»ϡ˄΢आक़࡯\x05**.

<br>

📝 NOTE: The Health Insurance Portability and Accountability Act from 1996 (HIPAA) creates [strict rules](https://www.law.cornell.edu/cfr/text/45/part-164/subpart-C) about how to store Protected Health Information (PHI). In section (a)(2)(iv) of [45 CFR 164.312](https://www.law.cornell.edu/cfr/text/45/164.312), it states that PHI (data at rest) must be encrypted. Since __data scrambling__ is not encryption, do not use it to store PHI.