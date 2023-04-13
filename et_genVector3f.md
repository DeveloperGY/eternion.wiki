## Signature
```c++
et_Vector3f et_genVector3f(float x, float y, float z)
```

### Parameters
`float x`: The x coordinate  
`float y`: The y coordinate  
`float z`: The z coordinate

### Return Value
`et_Vector3f`: A vector representing the specified point in 3D space

## Description
Generates a vector with the specified coordinates

## Uses
These vectors are used throughout Eternion and given their simple format, they can be easily converted into vectors from other libraries

## Example
```c++
et_Vector3f vec = et_genVector3f(3, 4, 5);
et_printVector3f(vec); // prints "v: (3, 4, 5)"
```