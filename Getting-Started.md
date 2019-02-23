The code is contained in one JavaScript file, which creates a single constructor function called **localDataStorage** in the global scope.

To use localDataStorage--
1. bring the code into your page (via <script> tags, direct copy, etc.)
1. instantiate it with a meaningful prefix

For example:

```
<script src="localDataStorage-1.2.0.min.js"></script>
```



```
<script>
    var localData = localDataStorage( 'passphrase.life' );
</script>
```

At this point all key names will have the prefix of **passphrase.life.** prepended to them (note the trailing period). Calling _localData.[set](.set)( 'authorName', 'Mac' )_ will store the **authorName** key as **passphrase.life.authorName** internally.