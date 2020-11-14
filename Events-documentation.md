# Events
---

## Description:
The Events is a module contains methods to trigger and listen events.

---

## Usage:

    events.trigger('event name', args[]);
    events.on('event name', callback);

---

## Example:

    // Create Events class
    let events = new Events();

    // Add event listener
    events.on('example-event', (arg1, arg2) => {
        console.log('arg1: ' + arg1 + '\narg2: ' + arg2);
    });

    for (let i = 0; i < 10; ++i) {
        // Trigger event
        events.trigger('example-event', [
            i,
            i * 2,
        ]);
    }

---

## Methods

### on(name, callback)

#### Description:
Subscribes the callback function to the trigger function of the same name

#### Params:
* name: _`String`_
* callback: _`Function`_

---

### trigger(name, args[]);

#### Description:
Calls all the callbacks which subscribed to the given name

#### Params:
* name: _`String`_
* args: _`Array`_



