# Shapes

---
## Description
Shapes describe collision geometry of body, you can add many shapes to body

## Constructor

#### Params
* \[options\]: _`Object`_
    * \[inertia\]: _`Number`_
    * \[radius\]: _`Number`_
    * \[filter\]: _`Filter`_
    * \[restitution\]: _`Number`_
    * \[friction\]: _`Number`_
    * \[frictionStatic\]: _`Number`_
    * \[surfaceVelocity\]: _`Number`_

#### Example
    // Create new Circle shape
    let circleShape = new Circle({
        radius: 0.5,
    });

    body.addShape(circleShape);

## Methods

### getBounds()

#### Description
Returns current bounds(AABB) of shape

---

### translate(offset)

#### Description
Translates the shape by a given offset

#### Params
* offset: _`Vector`_

---

### rotate(angle)

#### Description
Rotates the shape by a given angle

#### Params
* angle: _`Number`_

---

### contains(point)

#### Description
Returns true if the shape contains given point or false if not

#### Params
* point: _`Vector`_

---

### getPoint(index)

#### Description
Returns the vertex of shape with given index

#### Params
* index: _`Number`_

---

### getNormal(index, output)

#### Description
Returns the normal of shape with given index

#### Params
* index: _`Number`_
* output: _`Vector`_



