# remaining()

Calculate the remaining number of bytes in the input data buffer.

``` swift
public func remaining() -> Int 
```

This function returns the number of bytes remaining in the Serializer's input data buffer
by subtracting the current position from the total count of bytes.

## Returns

An Int representing the number of bytes remaining in the input data buffer.
