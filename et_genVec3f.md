## Signature
```c++
et_Vec3f et_genVec3f(float x, float y, float z)
```

### Parameters
`float x`: The x coordinate  
`float y`: The y coordinate  
`float z`: The z coordinate

### Return Value
`et_Vec3f`: A vector representing the specified point in 3D space

## Description
Generates a vector with the specified coordinates

## Uses
These vectors are used throughout Eternion and given their simple format they can be easily converted into vectors from other libraries

## Example
```c++
et_Vec3f vec = et_genVec3f(3, 4, 5);
et_printVec3f(vec); // prints "v: (3, 4, 5)"
```