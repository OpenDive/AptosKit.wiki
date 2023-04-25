# ClientConfig

Client Configuration for the REST client

``` swift
public struct ClientConfig 
```

## Initializers

### `init(expirationTtl:gasUnitPrice:maxGasAmount:transactionWaitInSeconds:)`

``` swift
public init(
        expirationTtl: Int = 600,
        gasUnitPrice: Int = 100,
        maxGasAmount: Int = 100_000,
        transactionWaitInSeconds: Int = 20
    ) 
```

## Properties

### `expirationTtl`

``` swift
public var expirationTtl: Int
```

### `gasUnitPrice`

``` swift
public var gasUnitPrice: Int
```

### `maxGasAmount`

``` swift
public var maxGasAmount: Int
```

### `transactionWaitInSeconds`

``` swift
public var transactionWaitInSeconds: Int
```
