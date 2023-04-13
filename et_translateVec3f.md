## Signature
```c++
et_Vec3f et_rotateVec3f(et_Vec3f v, et_Vec3f w);
```

### Parameters
`et_Vec3f v`: The vector to translate  
`et_Vec3f w`: The vector to translate by

### Return Value
`et_Vec3f`: The translated vector

## Description
Translates a vector and returns the result

## Uses
This is used to translate a vector through space

## Example
```c++
et_Vec3f t_vec = et_genVec3f(1, 0, 0);
et_Vec3f vec = et_genVec3f(3, 4 ,5);
vec = et_translateVec3f(vec, t_vec);
```