## Signature
```c++
Quat et_conjugateQuaternion(Quat q);
```

## Description
Returns the conjugate of the specified quaternion.

## Example
```c++
Quat q = et_genQuaternion(0, 1, 0, 0);
Quat r = et_conjugateQuaternion(q);
```