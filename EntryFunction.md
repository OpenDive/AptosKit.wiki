# EntryFunction

Aptos Blockchain Entry Function

``` swift
public struct EntryFunction: TransactionProtocol, Equatable 
```

## Inheritance

`Equatable`, [`TransactionProtocol`](./TransactionProtocol)

## Properties

### `module`

The module's ID

``` swift
public var module: ModuleId
```

### `function`

The function's name

``` swift
public var function: String
```

### `tyArgs`

The type tag arguments

``` swift
public var tyArgs: [TypeTag]
```

### `args`

The arguments themselves

``` swift
public var args: [Data]
```

## Methods

### `natural(_:_:_:_:)`

Create an EntryFunction instance using the given natural parameters.

``` swift
public static func natural(
        _ module: String,
        _ function: String,
        _ tyArgs: [TypeTag],
        _ args: [AnyTransactionArgument]
    ) throws -> EntryFunction 
```

This function creates an EntryFunction instance using the given natural parameters and returns the resulting instance.

#### Parameters

  - module: A string representation of the ModuleId of the entry function.
  - function: A string representation of the name of the entry function.
  - tyArgs: An array of TypeTag objects representing the type arguments of the entry function.
  - args: An array of AnyTransactionArgument objects representing the arguments of the entry function.

#### Throws

An error of type AptosError indicating that the ModuleId instance cannot be created from the given string representation or that an argument cannot be encoded.

#### Returns

An EntryFunction instance created using the given natural parameters.

### `deserialize(from:)`

``` swift
public static func deserialize(from deserializer: Deserializer) throws -> EntryFunction 
```

### `serialize(_:)`

``` swift
public func serialize(_ serializer: Serializer) throws 
```
