## Signature
```c++
et_Quat et_mulQuaternion(et_Quat l, et_Quat r);
```

### Parameters  
`et_Quat l`: The quaternion on the left  
`et_Quat r`: The quaternion on the right

### Return Value
`et_Quat`: The resulting quaternion of multiplying `l` and `r`

## Description
Multiplies two quaternions together, effectively combining their rotation.  
  
Because quaternion multiplication is not commutative, this function explicitly multiplies with `r` on the right and `l` on the left.

## Uses
The multiplication of two quaternions is the same as combining their rotations into a single quaternion. This is used in the rotation of a vector by a quaternion.

## Example
```c++
et_Quat q = et_genQuaternion(0, et_genVec3f(1, 0, 0)); // unit quaternion, representing no rotation

float r_rot = et_dToR(15); // 15 degrees in radians

et_Quat r = et_genQuaternion(r_rot, et_genVec3(0, 1, 0)); // 15 degree rotation about the y axis

et_Quat s = et_mulQuaternion(q, r); // combines quaternions q and r
```