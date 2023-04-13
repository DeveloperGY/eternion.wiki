## Signature
```c++
float et_normQuaternion(et_Quat q);
```

### Parameters
`et_Quat q`: The quaternion to calculate the norm of

### Return Value
`float`: The norm of the specified quaternion

## Description
This function returns the norm value of the specified quaternion.  
This is **NOT** the normalized quaternion, that would be returned by
```c++
et_Quat et_normalizeQuaternion(et_Quat q);
```

## Uses
The norm is used in calculating the inverse quaternion or normalizing a quaternion.

## Example
```c++
et_Quat q = et_genQuaternion(0, et_genVec3f(1, 0, 0));
float q_norm = et_normQuaternion(q);
```