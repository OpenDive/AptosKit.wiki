# Object

``` swift
public struct Object: ReadObjectProtocol 
```

## Inheritance

[`ReadObjectProtocol`](./ReadObjectProtocol)

## Initializers

### `init(allowUngatedTransfer:owner:)`

``` swift
public init(allowUngatedTransfer: Bool, owner: AccountAddress) 
```

## Properties

### `allowUngatedTransfer`

``` swift
public let allowUngatedTransfer: Bool
```

### `owner`

``` swift
public let owner: AccountAddress
```

### `structTag`

``` swift
public static let structTag: String = "0x1::object::ObjectCore"
```

## Methods

### `parse(_:)`

``` swift
public static func parse(_ resource: JSON) throws -> Object 
```
