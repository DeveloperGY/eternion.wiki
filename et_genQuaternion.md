## Signature
```c++
Quat et_genQuaternion(float a, float x, float y, float z);
```

## Description
Generates a quaternion based upon a vector specified by `x` `y` `z` and an angle measure(in radians) specified by `a`.  
  
The quaternion generated is normalized.

## Example
```c++
Quat q = et_genQuaternion(0, 1, 0, 0); // {1, 0, 0, 0} aka the unit quaternion
```