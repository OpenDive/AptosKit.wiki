# MultiEd25519Authenticator

``` swift
public struct MultiEd25519Authenticator: AuthenticatorProtocol 
```

## Inheritance

[`AuthenticatorProtocol`](./AuthenticatorProtocol)

## Initializers

### `init(publicKey:signature:)`

``` swift
public init(publicKey: MultiPublicKey, signature: MultiSignature) 
```

## Properties

### `publicKey`

``` swift
public var publicKey: MultiPublicKey
```

### `signature`

``` swift
public var signature: MultiSignature
```

## Methods

### `verify(_:)`

``` swift
public func verify(_ data: Data) throws -> Bool 
```

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> MultiEd25519Authenticator 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

### `isEqualTo(_:)`

``` swift
public func isEqualTo(_ rhs: AuthenticatorProtocol) -> Bool 
```
