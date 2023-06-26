# Token

``` swift
public struct Token: ReadObjectProtocol 
```

## Inheritance

[`ReadObjectProtocol`](./ReadObjectProtocol)

## Initializers

### `init(collection:index:description:name:uri:)`

``` swift
public init(
        collection: AccountAddress,
        index: Int,
        description: String,
        name: String,
        uri: String
    ) 
```

## Properties

### `collection`

``` swift
public let collection: AccountAddress
```

### `index`

``` swift
public let index: Int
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
public static let structTag: String = "0x4::token::Token"
```

## Methods

### `parse(_:)`

``` swift
public static func parse(_ resource: JSON) throws -> Token 
```
