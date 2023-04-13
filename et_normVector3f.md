## Signature
```c++
float et_normVector3f(et_Vector3f v);
```

### Parameters
`et_Vector3f v`: The vector to calculate the norm of

### Return Value
`float`: The norm of the specified vector

## Description
This function returns the norm value of the specified vector.  
This is **NOT** the normalized vector, that would be returned by
```c++
et_Vector3f et_normalizeVector3f(et_Vector3f v);
```

## Uses
The norm is used in normalizing a vector.

## Example
```c++
et_Vector3f vec = et_genVectpr(3, 4, 5);
float v_norm = et_normVector3f(v);
```