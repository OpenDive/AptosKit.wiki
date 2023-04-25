# AnyTransactionArgument

Used for wrapping transaction arguments for supporting both singular and array objects

``` swift
public struct AnyTransactionArgument 
```

## Initializers

### `init(_:)`

``` swift
public init<T: EncodingContainer>(_ base: TransactionArgument<T>) 
```

## Methods

### `encode()`

``` swift
public func encode() throws -> Data 
```
