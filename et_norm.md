## Signature
```c++
float et_norm(Quat q);
```

### Parameters

### Return Value

## Description
This function returns the norm value of the specified quaternion.  
This is **NOT** the normalized quaternion, that would be
```c++
Quat et_normalizeQuaternion(Quat q);
```

## Uses

## Example
```c++
Quat q = et_genQuaternion(0, 1, 0, 0);
float q_norm = et_norm(q);
```