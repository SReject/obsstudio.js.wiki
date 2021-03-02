### `SceneObject`
Details a scene

| Property  |  Type  |       Description       |
|-----------|:------:|:-----------------------:|
| `.name`   | string |  The name of the scene  |
| `.width`  | number |  the width of the scene |
| `.height` | number | The height of the scene |


### `StateObject`
Details the current state of the OBS-Browser and obsstudio.js
| Property          |              Type             | Description                                        |
|-------------------|:-----------------------------:|----------------------------------------------------|
| `.ready`           |            boolean            | `true` if obsstudio.js is ready, `false` otherwise |
| `.visible`         |            boolean            | Indicates if the browser-source is visible         |
| `.active`          |            boolean            | Indicates if the browser-source is active          |
| `.scene`           | [`SceneObject`](#sceneobject) | The current scene                                  |
| `.streaming`       |   [`StateEnum`](#stateenum)   | The current state of streaming                     |
| `.recording`       |   [`StateEnum`](#stateenum)   | The current state of recording                     |
| `.recordingPaused` |            boolean            | `true` if recording is paused; `false` otherwise   |
| `.replay`          |   [`StateEnum`](#stateenum)   | The current state of the replay buffer             |
| `.virtualCam`      |   [`StateEnum`](#stateenum)   | The current state of the virtual camera            |

### `StateEnum`
A numerical representation of the current state of a subject

| Value | Indicates                                                 |
|-------|-----------------------------------------------------------|
| 0     | The subject is inactive, stopping or otherwise not in use |
| 1     | The subject is in the process of being started            |
| 2     | The subject has started and is currently running          |
| 3     | The subject is in the process of being stopped            |

