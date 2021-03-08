# Convex (extends [Shape](https://github.com/fominvic81/Quark2d/wiki/Shapes-documentation))

---

The convex is a convex polygon [shape](https://github.com/fominvic81/Quark2d/wiki/Shapes-documentation)

---

## Constructor
#### Params (extends [Shape](https://github.com/fominvic81/Quark2d/wiki/Shapes-documentation))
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

### project(vector, [output])

#### Description
Returns index of the farthest vertex of convex in the given direction (output.index) and dot product of this vertex and given vector (output.value)

#### Params
* vector: _`Vector`_
* \[output\]: _`Object`_
