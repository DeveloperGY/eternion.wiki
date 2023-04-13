## Signature
```c++
et_Quat et_genQuaternion(float a, et_Vec3f v);
```
### Parameters
`float a`: Rotation angle measure in radians  
`float v`: Vector representing the axis of rotation

### Return Value
`et_Quat`: A quaternion that represents the specified axis and rotation angle

## Description
Generates a quaternion based upon angle axis representation specified.
  
### Warning !!!
**DO NOT** generate a quaternion with `v = (0, 0, 0)`  
This will lead to the zero element which will not be able to rotate and can lead to a divide by zero error.

To generate a quaternion that represents the default orientation do:
```c++
et_Vec3f axis_of_rotation = et_genVec3f(1, 0, 0);
et_genQuaternion(0, axis_of_rotation);
```
This generates the unit quaternion, which does not have the previously mentioned problems and will work as expected

## Uses
Quaternions can be used to rotate points/vectors around the origin while avoiding gimbal lock. There are various applications for them.

## Example
```c++
et_Vec3f axis_of_rotation = et_genVec3f(1, 0, 0);
et_Quat q = et_genQuaternion(0, axis_of_rotation); // 1 + 0i + 0j + 0k aka the unit quaternion
```