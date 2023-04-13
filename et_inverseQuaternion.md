## Signature
```c++
et_Quat et_inverseQuaternion(et_Quat q);
```

### Parameters
`et_Quat q`: The quaternion to calculate the inverse of

### Return Value
`et_Quat`: The inverse of the specified quaternion

## Description
Returns the inverse of the specified quaternion.

## Uses
The inverse quaternion is used to undo the extra scaling done when rotating a vector by a quaternion (but it does rotate it in the same direction by the same magnitude) and is the reason why when constructing a quaternion with axis angle representation you use half the angle you want to rotate by.

## Example
```c++
et_Quat q = et_genQuaternion(0, et_genVec3f(3, 4, 5));
et_Quat r = et_inverseQuaternion(q);
// et_mulQuaternion(q, r) would return the unit quaternion
```