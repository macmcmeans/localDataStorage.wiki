By design, the **localDataStorage** interface sends [custom events](LocalStorage-Events) locally to the same tab/window in which the storage change event occurred. Yet equally as convenient, it also **broadcasts** to any other tabs or windows on the same origin via the [Broadcast Channel API](https://developer.mozilla.org/en-US/docs/Web/API/Broadcast_Channel_API). In this way, browsing contexts can be kept in sync, if necessary.

(Web content's origin is defined by the _scheme_ (protocol), _hostname_ (domain), and _port_ of the URL used to access it. Two objects have the same origin only when the scheme, hostname, and port all match.)

The default channel name is _localDataStorage_ and can be renamed using the [broadcast](.broadcast) method. The channel name is stored in the [channel](.channel) property.

To listen on the channel, use code like this

````js
const myChannel = new BroadcastChannel( 'localDataStorage' );
myChannel.addEventListener( 'message', (event) => {
    console.log( event.data );
});
````
where the subscriber will receive a JSON detailing the change event, for example:

![image](https://user-images.githubusercontent.com/28242167/184190647-47c57a5b-e43b-4c29-879a-cca7975024e8.png)