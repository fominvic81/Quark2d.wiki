# Composite

---
## Description
Composite is a container for bodies and constraints. You can add or remove bodies or constraints from composite

#### Example
    
    const someBody = new Body(/*...*/);
    const someConstraint = new Constraint(/*...*/);
    const arrayOfBodies = [new Body(/*...*/), new Body(/*...*/)];
    const arrayOfObjects = [new Body(/*...*/), new Constraint(/*...*/), new Constraint(/*...*/)];

    const composite = new Composite();
    composite.addBody(someBody);
    composite.addConstraint(someConstraint);
    composite.addBody(arrayOfBodies);
    composite.add(arrayOfObjects);

---

## Methods

### add(objects)

#### Description
Adds given objects to the composite

#### Params
* objects: _`Body/Constraint/Array`_

---

### addBody(bodies)

#### Description
Adds given bodies to the composite

#### Params
* bodies: _`Body/Array`_

---

### removeBody(bodies)

#### Description
Removes given bodies from the composite

#### Params
* bodies: _`Body/Array`_

---

### getBody(id)

#### Description
Returns a body with the given id if the body exists in the composite

#### Params
* id: _`number`_

---

### hasBody(id)

#### Description
Returns true if the body with the given id exists in the composite

#### Params
* id: _`number`_

---

### allBodies(id)

#### Description
Returns all bodies that exists in the composite

---

### addConstraint(constraints)

#### Description
Adds given constraints to the composite

#### Params
* constraints _`Constraint/Array`_

---

### removeConstraint(constraints)

#### Description
Removes given constraints from the composite

#### Params
* constraints: _`Constraint/Array`_

---

### getConstraint(id)

#### Description
Returns a constraint with the given id if the constraint exists in the composite

#### Params
* id: _`number`_

---

### hasConstraint(id)

#### Description
Returns true if the constraint with the given id exists in the composite

#### Params
* id: _`number`_

---

### allConstraints(id)

#### Description
Returns all allConstraints that exists in the composite

---

### all()

#### Description
Returns the array of all bodies and constraints that exists in the composite

---

### clearBodies()

#### Description
Removes all bodies from the composite

---

### clearConstraints()

#### Description
Removes all constraints from the composite

---

### clear()

#### Description
Removes all objects from the composite
