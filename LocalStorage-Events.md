Native localStorage will not listen for change events fired from the same tab/page making the change, but fires only when the "storage area has been modified in the [context of another document](https://developer.mozilla.org/en-US/docs/Web/API/Window/storage_event)." This built-in limitation can be debilitating, but localDataStorage overcomes it.

By dispatching custom events, localDataStorage fires on storage key value changes, such as those made by the [set](.set) or [remove](.remove) methods. The event returns an activity timestamp and message, as well as expected
details about the affected key name with its old and new values. The old and new key value [data types](Supported-Data-Types) are also reported.

The following code shows everything the event reports:

```
// the function to call to catch emitted data
function nowICanSeeLocalStorageChangeEvents( e ) {
    console.log(
        "subscriber: "    + e.currentTarget.nodeName + "\n" +
        "timestamp: "     + e.detail.timestamp + " (" + new Date( e.detail.timestamp ) + ")" + "\n" +
        "prefix: "        + e.detail.prefix  + "\n" +
        "message: "       + e.detail.message + "\n" +
        "method: "        + e.detail.method  + "\n" +
        "old key: "       + e.detail.oldkey  + "\n" +
        "new key: "       + e.detail.newkey  + "\n" +
        "old value: "     + e.detail.oldval  + "\n" +
        "new value: "     + e.detail.newval  + "\n" +
        "old data type: " + e.detail.oldtype + "\n" +
        "new data type: " + e.detail.newtype
    );
};

// attach an event listener to our custom event
document.addEventListener(
    "localDataStorage"
    , nowICanSeeLocalStorageChangeEvents
    , false
);
```

The following methods may trigger a change event:<br>
[chopget](.chopget)<br>
[clear](.clear)<br>
[forceset](.forceset)<br>
[rename](.rename)<br>
[safeset](.safeset)<br>
[set](.set)<br>
[softset](.softset)<br>
[remove](.remove)