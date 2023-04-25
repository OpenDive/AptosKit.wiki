# UInt128Errors

An `ErrorType` for `UInt128` data types. It includes cases
for errors that can occur during string
conversion.

``` swift
public enum UInt128Errors : Error 
```

## Inheritance

`Error`

## Enumeration Cases

### `invalidString`

Input cannot be converted to a UInt128 value.

``` swift
case invalidString
```
