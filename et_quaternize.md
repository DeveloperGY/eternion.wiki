## Signature
```c++
et_Quat et_quaternize(et_Vec3f v);
```

### Parameters
`et_Vec3f v`: Vector to turn into quaternion form

### Return Value
`et_Quat`: The quaternion form of the specified quaternion

## Description
This function takes a vector and turns it into its quaternion form  
$Given: v = (3, 4, 5)$  
$q = 0 + 3i + 4j + 5k$

## Uses
This is mainly used internally for
```c++
et_rotateVec3f(et_Vec3f, et_Quat)
```
to allow for the multiplication between the quaternion and vector

## Example
```c++
et_Vec3f v = et_genVec3f(3, 4, 5);
et_Quat q = et_quaternize(v); // 0 + 3i + 4j + 5k
```