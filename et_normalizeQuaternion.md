## Signature
```c++
Quat et_normalizeQuaternion(Quat q);
```

## Description
Returns the normalized version of the quaternion.  
This is **NOT** the norm of the quaternion, that would be
```c++
float et_norm(Quat q);
```

## Example
```c++
Quat q = {0, 3, 4, 5} // initialized this way to represent a vector with a quaternion
Quat r = et_normalizeQuaternion(q);
```