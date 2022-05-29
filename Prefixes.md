When on the same domain, **prefixes** are the only thing that help keep your storage keys from being overwritten by someone else's use of localStorage. **Prefixes** also let you instantiate more than one copy of localDataStorage and use the same keys with each, provided you specify unique values.

**Prefixes** are strongly encouraged but are not mandatory and must be specified when localDataStorage starts up. A period (.) is used to separate the keyname from the **prefix**, but it may contain periods itself. As with all key names and key values, **prefixes** are multibyte Unicode‑safe.

EXAMPLES:

_Start the software specifying a typical prefix_<br>
z = localDataStorage( 'mac' ); --><br>
localDataStorage instantiated. Your specified prefix (**mac.**) adds 4 bytes to every key name (stored using 8 bytes).

_Start the software specifying an unconventional prefix_<br>
z = localDataStorage( '𝘁𝔥𝓲𝗌.𝓹ⓡ𝒆⒡ⓘ𝖝.𝓾𝘴𝖊𝑠.𝗹o𝖙𝐬.𝑜𝖋.𝕞ⓔ𝓂𝔬𝕣𝘆' ); --><br>
localDataStorage instantiated. Your specified prefix (**𝘁𝔥𝓲𝗌.𝓹ⓡ𝒆⒡ⓘ𝖝.𝓾𝘴𝖊𝑠.𝗹o𝖙𝐬.𝑜𝖋.𝕞ⓔ𝓂𝔬𝕣𝘆.**) adds 103 bytes to every key name (stored using 206 bytes).


_Start the software forcing no prefix_<br>
z = localDataStorage( '' ); --><br>
Empty prefix given (), but a usable prefix is strongly recommended to organize keys!<br>
localDataStorage instantiated. The specified prefix () adds 0 bytes to every key name (stored using 0 bytes).

_Start the software getting a random prefix_<br>
z = localDataStorage(); --><br>
No prefix specified. Creating a _random_ prefix --> **1588540882487:252103633**.<br>
localDataStorage instantiated. The random prefix (**1588540882487:252103633.**) adds 24 bytes to every key name (stored using 48 bytes).

When [starting localDataStorage](https://github.com/macmcmeans/localDataStorage/wiki/Getting-Started), you may also use a few [switches](https://github.com/macmcmeans/localDataStorage/wiki/Switches).