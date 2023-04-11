## Signature
```c++
Quat et_conjugateQuaternion(Quat q);
```

## Description
Returns the conjugate of the specified quaternion. This function is mainly used internally but is left in the api in case you need it.

## Example
```c++
Quat q = et_genQuaternion(0, 1, 0, 0);
Quat r = et_conjugateQuaternion(q);
```