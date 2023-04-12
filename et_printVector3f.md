## Signature
```c++
void et_printVector3f(et_Vector3f v);
```

### Parameters
`et_Vector3f v`: The vector to print

### Return Value
`void`

## Description
Prints a vector to stdout in the format of  
`"v: (v.x, v.y, v.z)\n"`

## Uses
This is used as an easy way to view the contents of your vectors

## Example
```c++
et_Vector3f vec = et_genVec(3, 4, 5);
et_printVector3f(vec); // prints "v: (3, 4, 5)"
```