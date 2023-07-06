# MultiAgentAuthenticator

``` swift
public struct MultiAgentAuthenticator: AuthenticatorProtocol 
```

## Inheritance

[`AuthenticatorProtocol`](./AuthenticatorProtocol)

## Initializers

### `init(sender:secondarySigner:)`

``` swift
public init(sender: Authenticator, secondarySigner: [(AccountAddress, Authenticator)]) 
```

## Properties

### `sender`

``` swift
public var sender: Authenticator
```

### `secondarySigner`

``` swift
public var secondarySigner: [(AccountAddress, Authenticator)]
```

## Methods

### `secondaryAddresses()`

Returns all of the account addresses of the secondary signers.

``` swift
public func secondaryAddresses() -> [AccountAddress] 
```

#### Returns

An array of AccountAddress objects

### `verify(_:)`

``` swift
public func verify(_ data: Data) throws -> Bool 
```

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> MultiAgentAuthenticator 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

### `isEqualTo(_:)`

``` swift
public func isEqualTo(_ rhs: AuthenticatorProtocol) -> Bool 
```
