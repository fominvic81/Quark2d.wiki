# Factory

---
## Description
Factory provides simple methods for creating bodies, shapes or composites

#### Example
    const rectangularBody = Factory.Body.rectangle(new Vector(6, 0), 0, 10, 1, {isStatic: true});

---

## Methods

### Factory.Body.circle(position, radius, [bodyOptions], [shapeOptions])

#### Description
Creates circle body

#### Params
* position: _`Vector`_
* radius: _`number`_
* \[bodyOptions\]: _`Object`_
* \[shapeOptions\]: _`Object`_

---

### Factory.Body.capsule(position, angle, length, radius, bodyOptions = {}, shapeOptions ={})

#### Description
Creates capsule body

#### Params
* position: _`Vector`_
* angle: _`number`_
* length: _`number`_
* radius: _`number`_
* \[bodyOptions\]: _`Object`_
* \[shapeOptions\]: _`Object`_

---

### Factory.Body.rectangle(position, angle, width, heigth, bodyOptions = {}, shapeOptions = {})

#### Description
Creates rectangle body

#### Params
* position: _`Vector`_
* angle: _`number`_
* width: _`number`_
* heigth: _`number`_
* \[bodyOptions\]: _`Object`_
* \[shapeOptions\]: _`Object`_

---

### Factory.Body.polygon(position, sides = 4, radius = 1, bodyOptions = {}, shapeOptions = {})

#### Description
Creates regular polygon

#### Params
* position: _`Vector`_
* sides: _`number`_
* radius: _`number`_
* \[bodyOptions\]: _`Object`_
* \[shapeOptions\]: _`Object`_

---

### Factory.Body.fromVertices(position, vertices, bodyOptions = {}, shapeOptions = {})

#### Description
Creates a body from set of vertices. If the vertices are concave, uses [poly-decomp](https://github.com/schteppe/poly-decomp.js)

#### Params
* position: _`Vector`_
* vertices: _`Array`_
* \[bodyOptions\]: _`Object`_
* \[shapeOptions\]: _`Object`_

---

TODO: Shape and Composite