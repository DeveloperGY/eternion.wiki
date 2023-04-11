## Signature
```c++
Quat et_genQuaternion(float a, float x, float y, float z);
```

## Description
Generates a quaternion based upon a vector specified by `x` `y` `z` and an angle measure(in radians) specified by `a`.
  
### Warning !!!
**DO NOT** generate a quaternion with `x=0` `y=0` `z=0`  
This will lead to a divide by zero error and you will not be able to rotate anything with the resultign quaternion.  
To generate a quaternion that represents the default orientation do:
```c++
et_genQuaternion(0, 1, 0, 0);
```
This generates the unit quaternion, which does not have the previously mentioned problems and will work as expected

## Example
```c++
Quat q = et_genQuaternion(0, 1, 0, 0); // {1, 0, 0, 0} aka the unit quaternion
```