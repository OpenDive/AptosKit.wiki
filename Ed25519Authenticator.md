# Ed25519Authenticator

``` swift
public struct Ed25519Authenticator: AuthenticatorProtocol 
```

## Inheritance

[`AuthenticatorProtocol`](./AuthenticatorProtocol)

## Initializers

### `init(publicKey:signature:)`

``` swift
public init(publicKey: PublicKey, signature: Signature) 
```

## Properties

### `publicKey`

``` swift
public let publicKey: PublicKey
```

### `signature`

``` swift
public let signature: Signature
```

## Methods

### `verify(_:)`

``` swift
public func verify(_ data: Data) throws -> Bool 
```

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> Ed25519Authenticator 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```

### `isEqualTo(_:_:)`

``` swift
public func isEqualTo(_ rhs: any AuthenticatorProtocol) -> Bool 
```
