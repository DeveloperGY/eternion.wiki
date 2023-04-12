## Signature
```c++
Quat et_mulQuaternion(Quat q, Quat r);
```

### Parameters
`Quat q`: The quaternion on the left  
`Quat r`: The quaternion on the right

### Return Value
`Quat`: The resulting quaternion of multiplying `q` and `r`

## Description
Multiplies two quaternions together, effectively combining their rotation.  
  
Because quaternion multiplication is not commutative, this function explicitly multiplies with `q` on the right and `r` on the left.

## Uses
The multiplication of two quaternions is the same as combining their rotations into a single quaternion. This is used in the rotation of a vector by a quaternion.

## Example
```c++
Quat q = et_genQuaternion(0, 1, 0, 0); // unit quaternion, representing no rotation

float r_rot = et_dToR(15); // 15 degrees in radians

Quat r = et_genQuaternion(r_rot, 0, 1, 0); // 15 degree rotation about the y axis

Quat s = et_mulQuaternion(q, r); // combines quaternions q and r
```