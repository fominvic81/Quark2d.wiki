# Convex (extends [Shape](https://github.com/fominvic81/Quark2d/wiki/Shapes-documentation))

---

The convex is a convex polygon [shape](https://github.com/fominvic81/Quark2d/wiki/Shapes-documentation)

---

## Constructor
#### Params
* \[options\]: _`Object`_
    * \[vertices\]: _`Array`_

#### Example
    let convexShape = new Convex({vertices: [
        new Vector(-1, -1),
        new Vector(1, -1),
        new Vector(1, 1),
        new Vector(-1, 1),
    ]});

---

## Methods

### getWorldNormals([nonCollinear])

#### Description
Returns current normals of the convex

#### Params
* nonCollinear: `Boolean`

---

### getWorldVertices()

#### Description
Returns current vertices of the convex