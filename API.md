This page describes the public API of [LaunchpadJS][launchpadjs].

## `launchpad`
The `launchpad` namespace is used to expose all the functionality that [LaunchpadJS][launchpadjs] offers.

### `#connect`
The `connect` method is used to create a connection with a Launchpad. Per default it tries to connect to a `Launchpad Mini`. You override the default by providing an options hash as argument with a key 'name' and value the name of the corresponding Launchpad.

`connect` returns a promise. If the promise resolves correctly it returns a `Launchpad`.

If you do not know the name of your Launchpad you can list all connected midi devices with the following code.

```js
navigator
    .requestMIDIAccess({sysex: false})
    .then(function(midiAccess){ 
        for(var input of midiAccess.inputs.values()){
            console.log(input.name)
        };
    });
```

## `Launchpad`
Object that interfaces with the physical Launchpad. You can use it to either lookup buttons or register `press` and `release` events.

[launchpadjs]: https://github.com/dvberkel/LaunchpadJS