## Signature
```c++
Quat et_genQuaternion(float a, float x, float y, float z);
```
### Parameters
`float a`: Rotation angle measure in radians  
`float x`: Value of the X component of the vector that represents the axis of rotation  
`float y`: Value of the X component of the vector that represents the axis of rotation  
`float z`: Value of the X component of the vector that represents the axis of rotation

### Return Value
`Quat`: A quaternion that represents the specified axis and rotation angle

## Description
Generates a quaternion based upon angle axis representation specified.
  
### Warning !!!
**DO NOT** generate a quaternion with `x=0` `y=0` `z=0`  
This will lead to a divide by zero error and you will not be able to rotate anything with the resulting quaternion.  
To generate a quaternion that represents the default orientation do:
```c++
et_genQuaternion(0, 1, 0, 0);
```
This generates the unit quaternion, which does not have the previously mentioned problems and will work as expected

## Uses
Quaternions can be used to rotate points about the origin while avoiding gimbal lock. There are various applications for them.

## Example
```c++
Quat q = et_genQuaternion(0, 1, 0, 0); // {1, 0, 0, 0} aka the unit quaternion
```