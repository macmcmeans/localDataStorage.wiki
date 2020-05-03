The code is contained in one JavaScript file, which creates a single constructor function called **localDataStorage** in the global scope.

To use [localDataStorage](https://github.com/macmcmeans/localDataStorage/wiki)--
1. bring the code into your page (via <script> tags, direct copy, etc.)
1. instantiate it with a meaningful prefix

The generic call would be something like this: **localDataStorage( [_prefix_](https://github.com/macmcmeans/localDataStorage/wiki/Prefixes), [_switch_](https://github.com/macmcmeans/localDataStorage/wiki/Switches) );**

For example:

```
<script src="localDataStorage-1.3.0.min.js"></script>

<script>
    var localData = localDataStorage( 'passphrase.life' );
</script>
```

At this point all key names will have the prefix **passphrase.life.** prepended to them (note the trailing period), so calling _[set](.set)( 'authorName', 'Mac' )_ will store the **authorName** key as **passphrase.life.authorName** internally.

To control how localDataStorage starts up, you may use a few [switches](https://github.com/macmcmeans/localDataStorage/wiki/Switches). You may also specify the storage key [prefix](https://github.com/macmcmeans/localDataStorage/wiki/Prefixes).