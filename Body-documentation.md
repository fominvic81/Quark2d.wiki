# Body

---
## Description
Bodies have position, angle, velocity, mass, area. You can apply forces, impulses and add the [shapes](https://github.com/fominvic81/Quark2d/wiki/Shapes-documentation) to the bodies. Bodies can be static, or dynamic

---

## Constructor
#### Params
* \[options\]: _`Object`_
    * \[position\]: _`Vector`_
    * \[angle\]: _`Number`_
    * \[mass\]: _`Number`_
    * \[density\]: _`Number`_
    * \[isStatic\]: _`Boolean`_
    * \[velocityDamping\]: _`Number`_
    * \[fixedRotation\]: _`Boolean`_


#### Example
    // Create new static body in position: (x: 0, y: 10)
    let body = new Body({
        position: new Vector(0, -10),
        isStatic: true,
    });

---

## Methods

### updateVelocity(delta)

#### Description
Updates acceleration and velocity of the body

#### Params
* delta: _`Number`_

---

### updatePosition()

#### Description
Updates position of the body

---

### addShape(shape, [updateCenterOfMass], [offset], [angle])

#### Description
Adds shape to the body

#### Params
* shape: _`Shape`_
* \[updateCenterOfMass\]: ) _`Boolean`_
* \[offset\]: ) _`Vector`_
* \[angle\]: ) _`Number`_

---

### updateCenterOfMass()

#### Description
Update center of mass of the body

---

### setPosition(position)

#### Description
Move the body to given position

#### Params
* position: _`Vector`_

---

### translate(offset)

#### Description
Move the body by given offset

#### Params
* offset: _`Vector`_

---

### setAngle(angle)

#### Description
Set the angle of body to given angle

#### Params
* angle: _`Number`_

---

### rotate(angle)

#### Description
Rotates the body by given angle

#### Params
* angle: _`Number`_

---

### setMass/Density(mass/density)

#### Description
Set mass/density to given

#### Params
* mass/density: _`Number`_

---

### getBounds()

#### Description
Returns current bounds(AABB) of the body

---

### setStatic(value)

#### Description
Set isStatic flag to the given value. If value is true sets zero acceleration and velocity

#### Params
* value: _`Boolean`_

### setSleeping(value)

#### Description
Set Sleeping flag to the given value

#### Params
* value: _`Number`_

#### Example
    body.setSleeping(Sleeping.AWAKE/SLEEPING/READY_FALL_ASLEEP)

// TODO applyForce, applyImpulse, setVelocity, setFixedRotation

