## Signature
```c++
et_Vector3f et_normalizeVector3f(et_Vector3f v);
```

### Parameters
`et_Vector3f v`: The vector to normalize

### Return Value
`et_Vector3f`: The normalized version of the specified vector

## Description
Returns the normalized version of the vector.  
This is **NOT** the norm of the vector, that would be returned by
```c++
float et_normVector3f(et_Vector3f v);
```

## Uses
The normalized vector is used to specify a direction.

## Example
```c++
et_Vector3f vec = et_genVector(3, 4, 5);
et_Vector3f normalized_vec = et_normalizeVector3f(vec);
```