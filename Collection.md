# Collection

``` swift
public struct Collection: ReadObjectProtocol 
```

## Inheritance

[`ReadObjectProtocol`](./ReadObjectProtocol)

## Initializers

### `init(creator:description:name:uri:)`

``` swift
public init(
        creator: AccountAddress,
        description: String,
        name: String,
        uri: String
    ) 
```

## Properties

### `creator`

``` swift
public let creator: AccountAddress
```

### `description`

``` swift
public let description: String
```

### `name`

``` swift
public let name: String
```

### `uri`

``` swift
public let uri: String
```

### `structTag`

``` swift
public static let structTag: String = "0x4::collection::Collection"
```

## Methods

### `parse(_:)`

``` swift
public static func parse(_ resource: JSON) throws -> Collection 
```
