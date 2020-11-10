# Engine

## Constructor

#### Params:
* \[options\]: _`Object`_
    * \[world\]: _`Composite`_
    * \[gravity\]: _`Vector`_
    * \[runner\]: _`Runner`_

#### Example:
    let engine = new Engine({
        gravity: new Vector(0, 10),
    });

## Methods

### update(timestamp)

#### Description:
Moves engine forward in time by 10 seconds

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









