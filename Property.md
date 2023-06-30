# Property

``` swift
public struct Property: Hashable 
```

## Inheritance

`Hashable`

## Initializers

### `init(name:propertyType:value:)`

``` swift
public init(name: String, propertyType: String, value: AnyHashable) 
```

## Properties

### `name`

``` swift
public let name: String
```

### `propertyType`

``` swift
public let propertyType: String
```

### `value`

``` swift
public let value: AnyHashable
```

### `BOOL`

``` swift
public static let BOOL: Int = 0
```

### `U8`

``` swift
public static let U8: Int = 1
```

### `U16`

``` swift
public static let U16: Int = 2
```

### `U32`

``` swift
public static let U32: Int = 3
```

### `U64`

``` swift
public static let U64: Int = 4
```

### `U128`

``` swift
public static let U128: Int = 5
```

### `U256`

``` swift
public static let U256: Int = 6
```

### `ADDRESS`

``` swift
public static let ADDRESS: Int = 7
```

### `BYTE_VECTOR`

``` swift
public static let BYTE_VECTOR: Int = 8
```

### `STRING`

``` swift
public static let STRING: Int = 9
```

## Methods

### `serializeValue()`

``` swift
public func serializeValue() throws -> Data 
```

### `toTransactionArguments()`

``` swift
public func toTransactionArguments() throws -> [AnyTransactionArgument] 
```

### `parse(_:_:_:)`

``` swift
public static func parse(_ name: String, _ propertyType: Int, _ value: Data) throws -> Property 
```

### `bool(_:_:)`

``` swift
public static func bool(_ name: String, _ value: Bool) -> Property 
```

### `u8(_:_:)`

``` swift
public static func u8(_ name: String, _ value: UInt8) -> Property 
```

### `u16(_:_:)`

``` swift
public static func u16(_ name: String, _ value: UInt16) -> Property 
```

### `u32(_:_:)`

``` swift
public static func u32(_ name: String, _ value: UInt32) -> Property 
```

### `u64(_:_:)`

``` swift
public static func u64(_ name: String, _ value: UInt64) -> Property 
```

### `u128(_:_:)`

``` swift
public static func u128(_ name: String, _ value: UInt128) -> Property 
```

### `u256(_:_:)`

``` swift
public static func u256(_ name: String, _ value: UInt256) -> Property 
```

### `string(_:_:)`

``` swift
public static func string(_ name: String, _ value: String) -> Property 
```

### `bytes(_:_:)`

``` swift
public static func bytes(_ name: String, _ value: Data) -> Property 
```

## Operators

### `==`

``` swift
public static func == (lhs: Property, rhs: Property) -> Bool 
```
