# U128Tag

UInt128 Type Tag

``` swift
public struct U128Tag: TypeProtcol, Equatable 
```

## Inheritance

`Equatable`, [`TypeProtcol`](./TypeProtcol)

## Methods

### `variant()`

``` swift
public func variant() -> Int 
```

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> U128Tag 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

## Operators

### `==`

``` swift
public static func ==(lhs: U128Tag, rhs: U128Tag) -> Bool 
```
