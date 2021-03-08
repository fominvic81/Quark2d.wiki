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

* offset: _`Vector`_

#### Description
Translates the shape by a given offset

---

### rotate(angle)

* angle: _`Number`_

#### Description
Rotates the shape by a given angle

---

### contains(point)

* point: _`Vector`_

#### Description
Returns true if the shape contains given point or false if not

---

### getPoint(index)

* index: _`Number`_

#### Description
Returns the vertex of shape with given index

---

### getNormal(index, output)

* index: _`Number`_
* output: _`Vector`_

#### Description
Returns the normal of shape with given index



