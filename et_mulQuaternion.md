## Signature
```c++
Quat et_mulQuaternion(Quat q, Quat r);
```

### Parameters

### Return Value

## Description
Multiplies two quaternions together, effectively combining their rotation.  
  
Because quaternion multiplication is not commutative, this function explicitly multiplies with `q` on the right and `r` ont he left.

## Uses

## Example
```c++
Quat q = et_genQuaternion(0, 1, 0, 0); // unit quaternion, representing no rotation

float r_rot = et_dToR(15); // 15 degrees in radians

Quat r = et_genQuaternion(r_rot, 0, 1, 0); // 15 degree rotation about the y axis

Quat s = et_mulQuaternion(q, r); // combines quaternions q and r
```