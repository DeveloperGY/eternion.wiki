## Signature
```c++ 
void et_printQuaternion(et_Quat q)
```

### Parameters
`et_Quat q`: The quaternion to be printed

### Return Value
`void`

## Description
prints a quaternion to stdout in the format of    
`"q: q.w + q.i + q.j + q.k\n"`

## Uses
This is used as an easy way to view the contents of your quaternions

## Example
```c++
et_Quat q = et_genQuaternion(0, et_genVec3f(1, 0, 0));
et_printQuaternion(q); // prints "q: 0 + 1i + 0j + 0k\n"
```