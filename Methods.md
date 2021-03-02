The following is a list of methods of the window.obsstudio object.

### `.getCurrentScene()` : *Promise<[SceneObject](Types-Structures#sceneobject)>*
Returns a promise the retrieves the current scene from the OBS Browser interface. Scripts shouldn't have to call this as the current scene is tracked and made available via `obsstudio.state`.


### `.getStatus()` : *Promise<[StateObject](Types-Structures#stateobject)>*
Returns a promise the retrieves the current status from the OBS Browser interface. Scripts shouldn't have to call this as the current state is tracked and made available via `obsstudio.state`.


### `.saveReplayBuffer()` : *void*
Tells the OBS Browser interface to save the current replay buffer


### `.on(eventName : string, handler: function, once? : boolean = true)` : *void*
Attaches an event listener that will be called when the event occurs

| Arg         |   Type   |          Required         | Description                                                 |
|-------------|:--------:|:-------------------------:|-------------------------------------------------------------|
| `eventName` |  string  |            yes            | The [event](events) to listen for                                 |
| `handler`   | function |            yes            | The handler function to call when the event occurs          |
| `once`      | boolean  | no<br>defaults to `false` | If true, the handler will be removed after the event occurs |


### `.once(eventName : string, handler : function)` : *void*
Alias for [.on](#oneventname--string-handler-function-once--boolean--true--void)(eventName, handler, true)


### `.off(eventName : string, handler: function, once? : boolean = true)` : *void*
Removes the first matching previously attached event listener.  
Listeners are removed in reverse order of which they were added


| Arg         |   Type   |          Required         | Description                                                 |
|-------------|:--------:|:-------------------------:|-------------------------------------------------------------|
| `eventName` |  string  |            yes            | The [event](events) to listen for                                 |
| `handler`   | function |            yes            | The handler function to call when the event occurs          |
| `once`      | boolean  | no<br>defaults to `false` | If true, the handler will be removed after the event occurs |


### `.onceOff(eventName : string, handler : function)` : *void*
Alias for [.off](#offeventname--string-handler-function-once--boolean--true--void)(eventName, handler, true)`  
