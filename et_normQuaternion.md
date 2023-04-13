## Signature
```c++
float et_normQuaternion(Quat q);
```

### Parameters
`Quat q`: The quaternion to calculate the norm of

### Return Value
`float`: The norm of the specified quaternion

## Description
This function returns the norm value of the specified quaternion.  
This is **NOT** the normalized quaternion, that would be returned by
```c++
Quat et_normalizeQuaternion(Quat q);
```

## Uses
The norm is used in calculating the inverse quaternion or normalizing a quaternion.

## Example
```c++
Quat q = et_genQuaternion(0, 1, 0, 0);
float q_norm = et_normQuaternion(q);
```