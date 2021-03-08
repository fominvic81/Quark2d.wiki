# Edge (extends [Shape](https://github.com/fominvic81/Quark2d/wiki/Shapes-documentation))

---

The edge is a line [shape](https://github.com/fominvic81/Quark2d/wiki/Shapes-documentation) that is described by two points (start and end)

---

## Constructor
#### Params (extends [Shape](https://github.com/fominvic81/Quark2d/wiki/Shapes-documentation))
* \[options\]: _`Object`_
    * \[start\]: _`Vector`_
    * \[end\]: _`Vector`_

#### Example
    let edgeShape = new Edge({
        start: new Vector(-1.5, 0),
        end: new Vector(1.5, 0),
        radius: 0.5,
    });

---

## Methods

### project(vector, [output])

#### Description
Returns index of the farthest vertex of edge in the given direction (output.index) and dot product of this vertex and given vector (output.value)

#### Params
* vector: _`Vector`_
* \[output\]: _`Object`_

---

### set(start, end)

#### Description
Sets the start and end of the edge to the given

#### Params
* start: _`Vector`_
* end: _`Vector`_
