# AccountAddressTag

AccountAddress Type Tag

``` swift
public struct AccountAddressTag: TypeProtcol, Equatable 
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
public static func deserialize(from deserializer: Deserializer) throws -> AccountAddressTag 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

## Operators

### `==`

``` swift
public static func ==(lhs: AccountAddressTag, rhs: AccountAddressTag) -> Bool 
```
