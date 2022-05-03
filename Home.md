As an interface for the HTML5 localStorage API, **localDataStorage** 1) lets you [set](.set) and [get](.get) keys while respecting native [data types](Supported-Data-Types), 2) provides simple [data scrambling](Data-Scrambling), 3) intelligently [compresses string data](String-Compression),  4) permits [query by key (name)](.haskey) as well as [query by (key) value](.hasval), and 5) facilitates shared storage [segmentation](Storage-Segmentation) in the same domain.

[Array Keys](Array-Keys) are a dedicated key type that facilitates working with array data in localStorage.

Because JavaScript is running in a single thread in the browser, there are no race conditions or concerns with atomicity using **localDataStorage**. Further, all methods are synchronous. (Obviously, this is not referring to _node.js_, where single-threaded JavaScript is running on a server; or _web workers_, where multiple processes are running in a single thread.)

Both the keyname and its value are case-sensitive. The **localDataStorage** wrapper can be considered a superset of web storage, and it fires its own [change events](LocalStorage-Events).

Data created under this software is considered to be generally incompatible with the HTML5 localStorage API. While keys can still be read (using _getItem_), since **localDataStorage** handles so much more than just strings, the default string values returned by localStorage won't make much sense. 

When you're ready to include this in your next project, it's easy to [get started](Getting-Started).

&nbsp;

### The usual suspects:

[clear](.clear) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [key](.key) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [remove](.remove) &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [set](.set) / [get](.get) 


&nbsp;

### The esoteric ones:

**Bypass**:<br>
[forceset](.forceset) / [forceget](.forceget)

**General query**:<br>
[haskey](.haskey), [hastype](.hastype), [hasval](.hasval)

**Security**:<br>
[safeset](.safeset) / [safeget](.safeget) 

[setscramblekey](.setscramblekey) / [getscramblekey](.getscramblekey)

**Utility**:<br>
[chopget](.chopget)

[rename](.rename)

[softset](.softset)