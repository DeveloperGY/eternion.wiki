## Signature
```c++
Quat et_rotateQuaternion(Quat q, Quat r);
```

### Parameters
`Quat q`: The vector to rotate  
`Quat r`: The quaternion that defines the rotation

### Return Value
`Quat`: The rotated vector

## Description
Rotates a vector(a quaternion with a 0 for its scalar value) by a quaternion and returns the resulting vector (again, a quaternion with a 0 for its scalar value)
  
Due to the non-communitive nature of quaternions, q has to be the vector and r is the rotation quaternion.

## Uses
This is used to rotate a vector by the rotation defined by the specified quaternion.

## Example
```c++
Quat rotx90 = et_genQuaternion(90, 1, 0, 0);
Quat vec = {0, 3, 4, 5};
vec = et_rotateQuaternion(vec, rotx90);
```