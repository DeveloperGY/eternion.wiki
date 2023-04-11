## Signature
```c++ 
void et_printQuaternion(Quat q)
```

## Description
prints a quaternion to stdout in the format of    
"q: q.w + q.i + q.j + q.k\n"

## Example
```c++
Quat q = {0, 1, 0, 0};
et_printQuaternion(q); // prints "q: 0 + 1i + 0j + 0k\n"
```