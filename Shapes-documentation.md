# Shapes

---
## Description:
Shapes describe collision geometry of body

## Constructor
#### Params:
* \[options\]: _`Object`_
    * \[inertia\]: _`Number`_
    * \[radius\]: _`Number`_
    * \[filter\]: _`Filter`_
    * \[restitution\]: _`Number`_
    * \[friction\]: _`Number`_
    * \[frictionStatic\]: _`Number`_

#### Example:
    // Create new Circle shape
    let circleShape = new Circle({
        radius: 0.5,
    });

    body.addShape(circleShape);

## Methods

### getWorldPosition()

#### Description:
Returns current position of shape

---

### getWorldAngle()

#### Description:
Returns current angle of shape

---

### getBounds()

#### Description:
Returns current bounds(AABB) of shape