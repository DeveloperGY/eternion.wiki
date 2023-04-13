## Signature
```c++
et_Vector3f et_rotateVector3f(et_Vector3f v, et_Quat q);
```

### Parameters
`et_Vector3f v`: The vector to rotate  
`et_Quat q`: The quaternion defining the desired rotation

### Return Value
`et_Vector3f`: The rotated vector

## Description
Rotates a vector by a quaternion and returns the resulting vector.

## Uses
This is used to rotate a vector by the rotation defined by the specified quaternion.

## Example
```c++
et_Quat rotx90 = et_genQuaternion(90, 1, 0, 0);
et_Vector3f vec = et_genVector3f(3, 4 ,5);
vec = et_rotateVector3f(vec, rotx90);
```