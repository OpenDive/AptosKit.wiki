# Extensions on Data

## Initializers

### `init(hex:)`

``` swift
init(hex: String) 
```

## Properties

### `bytes`

``` swift
var bytes: [UInt8] 
```

## Methods

### `checksum()`

Two octet checksum as defined in RFC-4880. Sum of all octets, mod 65536

``` swift
func checksum() -> UInt16 
```

### `hexEncodedString()`

``` swift
func hexEncodedString() -> String 
```
