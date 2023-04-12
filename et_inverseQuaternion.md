## Signature
```c++
Quat et_inverseQuaternion(Quat q);
```

### Parameters
`Quat q`: The quaternion to calculate the inverse of

### Return Value
`Quat`: The inverse of the specified quaternion

## Description
Returns the inverse of the specified quaternion.

## Uses
The inverse quaternion is used to undo the extra scaling done when rotating a vector by a quaternion (but it does rotate it in the same direction by the same magnitude) and is the reason why when constructing a quaternion with axis angle representation you use half the angle you want to rotate by.

## Example
```c++
Quat q = et_genQuaternion(0, 3, 4, 5);
Quat r = et_inverseQuaternion(q);
// et_mulQuaternion(q, r) would return the unit quaternion
```