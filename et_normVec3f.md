## Signature
```c++
float et_normVec3f(et_Vec3f v);
```

### Parameters
`et_Vec3f v`: The vector to calculate the norm of

### Return Value
`float`: The norm of the specified vector

## Description
This function returns the norm value of the specified vector.  
This is **NOT** the normalized vector, that would be returned by
```c++
et_Vec3f et_normalizeVec3f(et_Vec3f v);
```

## Uses
The norm is used in normalizing a vector.

## Example
```c++
et_Vec3f vec = et_genVec3f(3, 4, 5);
float v_norm = et_normVec3f(v);
```