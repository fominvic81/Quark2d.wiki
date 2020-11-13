# Runner

## Description:
The Runner module is an utility which provides a game loop

---

## Example:
    // Create a runner
    const runner = new Runner();

    // Add update and render events to runner
    runner.events.on('update', (ts) => {
        engine.update(ts);
    })
    runner.events.on('render', (ts) => {
        render.step(ts);
    });

    // Run runner
    runner.run();
    runner.runRender();

## Constructor
#### Params:
* \[options\]: _`Object`_
    * \[tps\]: _`Number`_

#### Example:
    let runner = new Runner({
        tps: 60,
    });

---

## Methods

### run()

#### Description:
Starts the game loop

---

### stop()

#### Description:
Stops the game loop

---

### setTps(tps)

#### Description:
Sets count of updates per second

#### Params:
* \[tps\]: _`Number`_

---

### runRender()

#### Description:
Starts the rendering loop

---

### stopRender()

#### Description:
Stops the rendering loop

---

## Events

### before-update

#### Description:
Triggered before runner update

#### Params:
* timestamp: _`Object`_

---

### update
#### Description:
Triggered during runner update

#### Params:
* timestamp: _`Object`_

---

### after-update
#### Description:
Triggered after runner update

#### Params:
* timestamp: _`Object`_

---

### before-tick

#### Description:
Triggered before runner tick

#### Params:
* timestamp: _`Object`_

---

### tick
#### Description:
Triggered during runner tick and before runner update

#### Params:
* timestamp: _`Object`_

---

### after-tick
#### Description:
Triggered after runner tick and update

#### Params:
* timestamp: _`Object`_

---

### before-render

#### Description:
Triggered before rendering

#### Params:
* timestamp: _`Object`_

---

### render
#### Description:
Triggered during rendering

#### Params:
* timestamp: _`Object`_

---

### after-render
#### Description:
Triggered after rendering

#### Params:
* timestamp: _`Object`_

---






