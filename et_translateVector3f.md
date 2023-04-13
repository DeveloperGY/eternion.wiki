## Signature
```c++
et_Vector3f et_rotateVector3f(et_Vector3f v, et_Vector3f w);
```

### Parameters
`et_Vector3f v`: The vector to translate  
`et_Vector3f w`: The vector to translate by

### Return Value
`et_Vector3f`: The translated vector

## Description
Translates a vector and returns the result

## Uses
This is used to translate a vector through space

## Example
```c++
et_Vector3f t_vec = et_genVector3f(1, 0, 0);
et_Vector3f vec = et_genVector3f(3, 4 ,5);
vec = et_translateVector3f(vec, t_vec);
```