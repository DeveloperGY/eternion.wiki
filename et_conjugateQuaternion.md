## Signature
```c++
Quat et_conjugateQuaternion(Quat q);
```
### Parameters
`Quat q`: The quaternion to calculate the conjugate of
### Return Value
`Quat`: The conjugate of the specified quaternion

## Description
Calculates and returns the conjugate of the specified quaternion.
  
## Uses
The conjugate of a quaternion can be used to find the inverse of the original quaternion, which is used in rotating a pure quaternions (vectors). It can also be used to find the unit quaternion (q = 1)
  
## Example
```c++
Quat q = et_genQuaternion(0, 1, 0, 0);
Quat r = et_conjugateQuaternion(q);
```