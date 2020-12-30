# Render

---
## Description:
The render is a module, that provides methods of rendering world, based on HTML5 canvas

---
## Constructor
#### Params:
* engene: _`Engine`_
* \[options\]: _`Object`_
    * \[element\]: _`HTMLElement`_
    * \[canvas\]: _`HTMLCanvas`_
    * \[backgroundColor\]: _`Color`_
    * \[showBodies\]: _`Boolean`_
    * \[showConstraints\]: _`Boolean`_
    * \[showAngleIndicator\]: _`Boolean`_
    * \[showSleeping\]: _`Boolean`_
    * \[showRadius\]: _`Boolean`_
    * \[showCollisions\]: _`Boolean`_
    * \[showNormals\]: _`Boolean`_
    * \[showBounds\]: _`Boolean`_
    * \[showPositionImpulses\]: _`Boolean`_
    * \[showVelocity\]: _`Boolean`_
    * \[showAngularVelocity\]: _`Boolean`_
    * \[showBroadphaseGrid\]: _`Boolean`_
    * \[showPositions\]: _`Boolean`_
    * \[showConstraintBounds\]: _`Boolean`_
    * \[showVertexIds\]: _`Boolean`_
    * \[showStatus\]: _`Boolean`_

---

## Methods

#### step(timestamp)

#### Description:
Renders world. Step should be called every time the scene changes

#### Params:
* timestamp: _`Object`_
    * delta: _`Number`_

---

## Events

### before-step

#### Description:
Triggered before rendering

#### Params:
* event: _`Object`_
    * render: _`Render`_
    * timestamp: _`Object`_

---

### after-step

#### Description:
Triggered after rendering

#### Params:
* event: _`Object`_
    * render: _`Render`_
    * timestamp: _`Object`_




