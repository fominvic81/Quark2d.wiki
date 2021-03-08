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