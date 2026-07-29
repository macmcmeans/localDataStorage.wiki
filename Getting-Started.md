The code is contained in one JavaScript file, designed against [Christian Heilmann’s Revealing Module pattern](https://christianheilmann.com/2007/08/22/again-with-the-module-pattern-reveal-something-to-the-world/). It returns an Immediately Invoked Function Expression ([IIFE](https://en.wikipedia.org/wiki/Immediately_invoked_function_expression)) that creates an isolated local scope for all methods and variables to prevent global pollution. So, it’s an “IIFE-wrapped factory returning a revealing module.”

This approach lets you call multiple instances of **localDataStorage** with initialization parameters.

To use [localDataStorage](https://github.com/macmcmeans/localDataStorage/wiki)--
1. bring the code into your page (via <script> tags, direct copy, etc.)
1. instantiate it with a meaningful prefix (to provide namespacing)

The generic call would look something like **localDataStorage( [prefix](https://github.com/macmcmeans/localDataStorage/wiki/Prefixes), [switch](https://github.com/macmcmeans/localDataStorage/wiki/Switches) )**.

For example:

```js
<script
    src="https://cdn.jsdelivr.net/gh/macmcmeans/localDataStorage@master/localDataStorage-3.0.0.min.js" 
    integrity="sha512-dEhk3bL90qpWkcHCJDErHbZEY7hGc4ozmKss33HSjwMeSBKBtiw/XVIE7tb5u+iOEp6dTIR9sCWW7J3txeTQIw==" 
    crossorigin="anonymous"
></script>
```

```js
<script>
    > const lds = localDataStorage( 'prismCipher' );
    💼 localDataStorage instantiated. Your specified prefix (prismCipher.) adds 12 bytes to every key name (stored using 24 bytes).
    
    // create a handy Array Key
    > lds.set( 'authorName', ['Mac'] );
 
    // check storage requirements for the key's value
    > lds.valbytes( 'authorName' );
    '6 bytes'

    // query the data type
    > lds.showtype( 'authorName' );
    'array'

    // explicitly check the data type
    > lds.isarray( 'authorName' );
    true

    // add another value to the key
    > lds.push( 'authorName', 'McMeans' );
   
    // rename the key
    > lds.rename( 'authorName', 'author' );

    // get the key's value
    > lds.get( 'author' );
    ['Mac', 'McMeans']
    
    // check the Array Key for a certain value
    >lds.contains( 'author', 'Mac' );
    true

    // prepend value to key (at start of array)
    > lds.push( 'author', 'Big', 1 );

    // get the updated value
    > lds.get( 'author' );
    ['Big', 'Mac', 'McMeans']
 
    // rename an element (at 2nd index)
    > lds.poke( 'author', 'William', 2 );
    
    // yank an element (using value literal);
    > lds.pull( 'author', 'Big' );

    // get the latest value
    > lds.get( 'author' );
    ['William', 'McMeans']
</script>
```

At this point all key names will have the prefix **passphrase.life.** prepended to them (note the trailing period), so calling _[set](.set)( 'authorName', ['Mac'] )_ will store the **authorName** Array Key as **passphrase.life.authorName** internally with a value of **['Mac']**.

To control how localDataStorage starts up, you may use a few [switches](https://github.com/macmcmeans/localDataStorage/wiki/Switches). You should specify a [prefix](https://github.com/macmcmeans/localDataStorage/wiki/Prefixes) to prevent storage contamination.