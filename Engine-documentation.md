# Engine

---
## Description:
The engine is a controller that manages the simulation of the world

---

## Constructor
#### Params:
* \[options\]: _`Object`_
    * \[world\]: _`Composite`_
    * \[gravity\]: _`Vector`_
    * \[broadphase\]: _`Broadphase`_
    * \[midphase\]: _`Midphase`_
    * \[narrowphase\]: _`Narrowphase`_
    * \[solver\]: _`Solver`_
    * \[sleeping\]: _`Sleeping`_

#### Example:
    let engine = new Engine({
        gravity: new Vector(0, 10),
    });

---

## Methods

### update(timestamp)

#### Description:
Moves engine forward in time by timestamp.delta

#### Params:
* timestamp: `Object`
    * delta: `Number`
    * \[tps\]: `Number`
    * \[time\]: `Number`

#### Example:
    let lastUpdate = performance.now() / 1000;

    function update(){
        setTimeout(update, 0);
    
        // Compute current time
        let now = performance.now() / 1000;

        // Compute elapsed time since last update
        let delta = now - lastUpdate;

        // Create timestamp object
        let timestamp = {delta};

        // Move engine forward in time
        engine.update(timestamp);

        lastUpdate = now;
    }

    update();

---

## Events

### before-update

#### Description:
Triggered before engine update

#### Params:
* event: _`Object`_
    * engine: _`Engine`_
    * timestamp: _`Object`_

---

### update
#### Description:
Triggered during engine update

#### Params:
* event: _`Object`_
    * engine: _`Engine`_
    * timestamp: _`Object`_

---

### after-update
#### Description:
Triggered after engine update

#### Params:
* event: _`Object`_
    * engine: _`Engine`_
    * timestamp: _`Object`_

---

### started-collisions
#### Description:
Triggered after engine update but before solving pairs and gives all pairs which started collision in the current engine update

#### Params:
* event: _`Object`_
    * pairs: _`Array`_

---

### active-collisions
#### Description:
Triggered after engine update but before solving pairs and gives all pairs which are colliding in the current engine update

#### Params:
* event: _`Object`_
    * pairs: _`Array`_

---

### ended-collisions
#### Description:
Triggered after engine update but before solving pairs and gives all pairs which ended collision in the current engine update

#### Params:
* event: _`Object`_
    * pairs: _`Array`_

---

### started-collisions-after-solve
#### Description:
Triggered after engine update and solving and gives all pairs which started collision in the current engine update

#### Params:
* event: _`Object`_
    * pairs: _`Array`_

---

### active-collisions-after-solve
#### Description:
Triggered after engine update and solving and gives all pairs which are colliding in the current engine update

#### Params:
* event: _`Object`_
    * pairs: _`Array`_

---

### ended-collisions-after-solve
#### Description:
Triggered after engine update and solving, and gives all pairs which ended collision in the current engine update

#### Params:
* event: _`Object`_
    * pairs: _`Array`_




