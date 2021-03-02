The following is a list of properties of the `window.obsstudio` object.


### `.pluginVersion` - *string*
The OBS Browser version

### `.libraryVersion` - *string*
The obsstudio.js library version

### `.state` - [*StateObject*]()
The current state of obs as tracked by the library

### `.isReady` - *promise*
A promise that resolves once the library has received the current scene and status from the OBS Browser interface

### `.STATE` - *enumerate*
A list of const enumerate values indicative of the current state(starting, started, stopping, stopped) of various OBS features.  
This is provided so as to keep "magic numbers" out of code.

```js
{
    STOPPED:  0,
    STARTING: 1,
    STARTED:  2,
    STOPPING: 3
}
```

