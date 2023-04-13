## Signature
```c++
et_Vec3f et_rotateVec3f(et_Vec3f v, et_Quat q);
```

### Parameters
`et_Vec3f v`: The vector to rotate  
`et_Quat q`: The quaternion defining the desired rotation

### Return Value
`et_Vec3f`: The rotated vector

## Description
Rotates a vector by a quaternion and returns the resulting vector.

## Uses
This is used to rotate a vector by the rotation defined by the specified quaternion.

## Example
```c++
et_Quat rotx90 = et_genQuaternion(90, et_genVec3f(1, 0, 0));
et_Vec3f vec = et_genVec3f(3, 4 ,5);
vec = et_rotateVec3f(vec, rotx90);
```