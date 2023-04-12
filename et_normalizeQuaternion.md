## Signature
```c++
Quat et_normalizeQuaternion(Quat q);
```

### Parameters
`Quat q`: The quaternion to normalize

### Return Value
`Quat`: The normalized version of the specified quaternion

## Description
Returns the normalized version of the quaternion.  
This is **NOT** the norm of the quaternion, that would be returned by
```c++
float et_norm(Quat q);
```

## Uses
The normalized quaternion is used to make sure that when rotating a vector, it rotates by a standard amount

## Example
```c++
Quat q = {0, 3, 4, 5} // initialized this way to represent a vector with a quaternion
Quat r = et_normalizeQuaternion(q);
```