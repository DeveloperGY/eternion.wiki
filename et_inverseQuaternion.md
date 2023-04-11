## Signature
```c++
Quat et_inverseQuaternion(Quat q);
```

## Description
Returns the inverse of the specified quaternion.

## Example
```c++
Quat q = et_genQuaternion(0, 3, 4, 5);
Quat r = et_inverseQuaternion(q);
// et_mulQuaternion(q, r) would return the unit quaternion
```