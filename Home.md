# Types

  - [Wallet](./Wallet):
    Represents an Aptos wallet.
  - [Serializer](./Serializer):
    A BCS (Binary Canonical Serialization) Serializer meant for serializing data
  - [Mnemonic](./Mnemonic):
    Used for deriving BIP39 Phrases
  - [HTTPMethod](./HTTPMethod):
    Uses URLRequest to set up a HTTPMethod, and implement default values for the method cases.
  - [AptosError](./AptosError)
  - [SeedMode](./SeedMode)
  - [Mnemonic.Error](./Mnemonic_Error)
  - [Wordlists](./Wordlists)
  - [UInt128Errors](./UInt128Errors):
    An `ErrorType` for `UInt128` data types. It includes cases
    for errors that can occur during string
    conversion.
  - [Account](./Account):
    Aptos Blockchain Account
  - [Ed25519BIP32](./Ed25519BIP32):
    Used for deriving Seed Phrases for the HDWallet
  - [RotatingProofChallenge](./RotatingProofChallenge):
    Used for the rotating proof challenge for the Aptos Blockchain
  - [AccountAddress](./AccountAddress):
    The Aptos Blockchain Account Address
  - [Ed25519Authenticator](./Ed25519Authenticator)
  - [MultiAgentAuthenticator](./MultiAgentAuthenticator)
  - [MultiEd25519Authenticator](./MultiEd25519Authenticator)
  - [ClientConfig](./ClientConfig):
    Client Configuration for the REST client
  - [AccountResponse](./AccountResponse):
    Response to the Get Account REST endpoint
  - [AptosRestClientError](./AptosRestClientError):
    An error associated with the Aptos REST Client
  - [InfoResponse](./InfoResponse):
    The API response to Get Info REST endpoint
  - [Collection](./Collection)
  - [InvalidPropertyType](./InvalidPropertyType)
  - [Object](./Object)
  - [Property](./Property)
  - [PropertyMap](./PropertyMap)
  - [Royalty](./Royalty)
  - [Token](./Token)
  - [AnyTransactionArgument](./AnyTransactionArgument):
    Used for wrapping transaction arguments for supporting both singular and array objects
  - [EntryFunction](./EntryFunction):
    Aptos Blockchain Entry Function
  - [ModuleBundle](./ModuleBundle):
    Aptos Blockchain Module Bundle
  - [ModuleId](./ModuleId):
    Aptos Blockchain Module ID
  - [MultiAgentRawTransaction](./MultiAgentRawTransaction):
    Aptos Blockchain Multi-Agent Raw Transaction
  - [RawTransaction](./RawTransaction)
  - [Script](./Script)
  - [ScriptArgument](./ScriptArgument):
    Aptos Blockchain Script Argument
  - [SignedTransaction](./SignedTransaction):
    Aptos Blockchain Signed Transaction
  - [TransactionArgument](./TransactionArgument):
    Aptos Blockchain Transaction Argument
  - [AccountAddressTag](./AccountAddressTag):
    AccountAddress Type Tag
  - [BoolTag](./BoolTag):
    Bool Type Tag
  - [StructTag](./StructTag):
    Struct Type Tag
  - [StructTagValue](./StructTagValue):
    The value contents of a Struct Tag
  - [U128Tag](./U128Tag):
    UInt128 Type Tag
  - [U16Tag](./U16Tag):
    UInt16 Type Tag
  - [U256Tag](./U256Tag):
    UInt256 Type Tag
  - [U32Tag](./U32Tag):
    UInt32 Type Tag
  - [U64Tag](./U64Tag):
    UInt64 Type Tag
  - [U8Tag](./U8Tag):
    UInt8 Type Tag
  - [UInt128](./UInt128):
    A 128-bit unsigned integer value type.
    Storage is based upon a tuple of 2, 64-bit, unsigned integers.
  - [MultiPublicKey](./MultiPublicKey):
    The ED25519 Multi-Public Key
  - [MultiSignature](./MultiSignature):
    The ED25519 Multi-Signature
  - [PrivateKey](./PrivateKey):
    The ED25519 Private Key
  - [PublicKey](./PublicKey):
    The ED25519 Public Key
  - [Signature](./Signature):
    The ED25519 Signature

# Protocols

  - [AuthenticatorProtocol](./AuthenticatorProtocol)
  - [EncodingContainer](./EncodingContainer)
  - [EncodingProtocol](./EncodingProtocol)
  - [KeyProtocol](./KeyProtocol)
  - [ReadObjectProtocol](./ReadObjectProtocol)
  - [TransactionProtocol](./TransactionProtocol)
  - [TypeProtcol](./TypeProtcol)

# Global Functions

  - [decodeData(\_:​with:​keyDecodingStrategy:​dataDecodingStrategy:​dateDecodingStrategy:​)](./decodeData\(__with_keyDecodingStrategy_dataDecodingStrategy_dateDecodingStrategy_\)):
    Decode a data object using `JSONDecoder.decode()`.
  - [asyncData(with:​method:​headers:​body:​)](./asyncData\(with_method_headers_body_\)):
    Takes a `URL` input, along with header information, and converts it into a `URLRequest`;
    and fetches the data using an `Async` `Await` wrapper for the older `dataTask` handler.
  - [decodeUrl(\_:​with:​)](./decodeUrl\(__with_\)):
    Decode a `URL` to the type `T` using either `asyncData()` for the Production Server;
    or using `decode()` for the Mock Server.
  - [decodeUrl(with:​\_:​)](./decodeUrl\(with___\)):
    Decodes the contents of the specified URL into a JSON object using the specified HTTP method.
  - [decodeUrl(with:​\_:​)](./decodeUrl\(with___\)):
    Decodes the contents of the specified URL into a `JSON` object using the specified HTTP method and request body.
  - [decodeUrl(with:​\_:​\_:​)](./decodeUrl\(with_____\)):
    Decodes the contents of the specified URL into a `JSON` object using the specified HTTP headers and request body.
  - [verify(\_:​)](./verify\(__\)):
    Verifies the authenticity of a given data.
  - [deserialize(from:​)](./deserialize\(from_\))
  - [serialize(\_:​)](./serialize\(__\))
  - [readObject(address:​)](./readObject\(address_\)):
    Fetches and returns a `ReadObject` from the given account address.
  - [createCollectionPayload(*:​*:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​)](./createCollectionPayload\(______________________________\)):
    Constructs a `TransactionPayload` for creating a new token collection.
  - [createCollection(*:​*:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​\_:​)](./createCollection\(________________________________\)):
    Creates a new token collection using the given parameters.
  - [mintTokenPayload(*:​*:​\_:​\_:​\_:​)](./mintTokenPayload\(__________\)):
    Constructs a TransactionPayload for minting a new token within a specified collection.
  - [mintToken(*:​*:​\_:​\_:​\_:​\_:​)](./mintToken\(____________\)):
    Mints a new token within a specified collection using the given parameters.
  - [mintSoulBoundToken(*:​*:​\_:​\_:​\_:​\_:​\_:​)](./mintSoulBoundToken\(______________\)):
    Mints a new soul-bound token within a specified collection using the given parameters.
  - [burnToken(*:​*:​)](./burnToken\(____\)):
    Burns a token from the given creator's account.
  - [freezeToken(*:​*:​)](./freezeToken\(____\)):
    Freezes the transfer of a token from the given creator's account.
  - [unfreezeToken(*:​*:​)](./unfreezeToken\(____\)):
    Unfreezes the transfer of a token from the given creator's account.
  - [addTokenProperty(*:​*:​\_:​)](./addTokenProperty\(______\)):
    Adds a property to a token from the given creator's account.
  - [removeTokenProperty(*:​*:​\_:​)](./removeTokenProperty\(______\)):
    Removes a property from a token from the given creator's account.
  - [updateTokenProperty(*:​*:​\_:​)](./updateTokenProperty\(______\)):
    Updates a property of a token from the given creator's account.
  - [fundAccount(*:​*:​)](./fundAccount\(____\)):
    Fund an account on the blockchain with a specified amount of currency.
  - [account(\_:​ledgerVersion:​)](./account\(__ledgerVersion_\))
  - [accountBalance(\_:​\_:​)](./accountBalance\(____\))
  - [accountSequenceNumber(\_:​\_:​)](./accountSequenceNumber\(____\))
  - [accountResource(\_:​\_:​\_:​)](./accountResource\(______\))
  - [accountResources(\_:​\_:​)](./accountResources\(____\))
  - [getTableItem(\_:​\_:​\_:​\_:​\_:​\_:​)](./getTableItem\(____________\))
  - [aggregatorValue(\_:​\_:​\_:​)](./aggregatorValue\(______\))
  - [info()](./info\(\))
  - [simulateTransaction(\_:​\_:​)](./simulateTransaction\(____\))
  - [submitBcsTransaction(\_:​)](./submitBcsTransaction\(__\))
  - [submitTransaction(\_:​\_:​)](./submitTransaction\(____\))
  - [transactionPending(\_:​)](./transactionPending\(__\))
  - [waitForTransaction(\_:​)](./waitForTransaction\(__\))
  - [createMultiAgentBcsTransaction(\_:​\_:​\_:​)](./createMultiAgentBcsTransaction\(______\))
  - [createBcsTransaction(\_:​\_:​)](./createBcsTransaction\(____\))
  - [createBcsTransaction(\_:​\_:​\_:​)](./createBcsTransaction\(______\))
  - [createBcsSignedTransaction(\_:​\_:​)](./createBcsSignedTransaction\(____\))
  - [createBcsSignedTransaction(\_:​\_:​\_:​)](./createBcsSignedTransaction\(______\))
  - [transfer(\_:​\_:​\_:​)](./transfer\(______\))
  - [bcsTransfer(\_:​\_:​\_:​)](./bcsTransfer\(______\))
  - [createCollection(\_:​\_:​\_:​\_:​)](./createCollection\(________\))
  - [createToken(\_:​\_:​\_:​\_:​\_:​\_:​\_:​)](./createToken\(______________\))
  - [offerToken(\_:​\_:​\_:​\_:​\_:​\_:​\_:​)](./offerToken\(______________\))
  - [claimToken(\_:​\_:​\_:​\_:​\_:​\_:​)](./claimToken\(____________\))
  - [directTransferToken(\_:​\_:​\_:​\_:​\_:​\_:​\_:​)](./directTransferToken\(______________\))
  - [getToken(\_:​\_:​\_:​\_:​\_:​)](./getToken\(__________\))
  - [getTokenBalance(\_:​\_:​\_:​\_:​\_:​)](./getTokenBalance\(__________\))
  - [getTokenData(\_:​\_:​\_:​\_:​)](./getTokenData\(________\))
  - [getCollection(\_:​\_:​)](./getCollection\(____\))
  - [publishPackage(\_:​\_:​\_:​)](./publishPackage\(______\))
  - [deserialize(from:​)](./deserialize\(from_\))
  - [serialize(\_:​)](./serialize\(__\))
  - [deserialize(from:​)](./deserialize\(from_\))
  - [serialize(\_:​)](./serialize\(__\))
  - [remaining()](./remaining\(\)):
    Calculate the remaining number of bytes in the input data buffer.
  - [bool()](./bool\(\)):
    Deserialize a boolean value from the Serializer's input data buffer.
  - [toBytes(\_:​)](./toBytes\(__\)):
    Deserialize a Data object from the Deserializer's input data buffer.
  - [fixedBytes(length:​)](./fixedBytes\(length_\)):
    Deserialize a fixed-length Data object from the Deserializer's input data buffer.
  - [map(keyDecoder:​valueDecoder:​)](./map\(keyDecoder_valueDecoder_\)):
    Deserialize a dictionary of key-value pairs from the Deserializer's input data buffer.
  - [sequence(valueDecoder:​)](./sequence\(valueDecoder_\)):
    Deserialize a sequence of values from the Deserializer's input data buffer.
  - [string(\_:​)](./string\(__\)):
    Deserialize a string from the Deserializer's input data buffer.
  - [*struct(*:​)](./_struct\(__\)):
    Deserialize a structure that conforms to the KeyProtocol from the Deserializer's input data buffer.
  - [u8(\_:​)](./u8\(__\)):
    Deserialize a UInt8 value from the Deserializer's input data buffer.
  - [u16(\_:​)](./u16\(__\)):
    Deserialize a UInt16 value from the Deserializer's input data buffer.
  - [u32(\_:​)](./u32\(__\)):
    Deserialize a UInt32 value from the Deserializer's input data buffer.
  - [u64(\_:​)](./u64\(__\)):
    Deserialize a UInt64 value from the Deserializer's input data buffer.
  - [u128(\_:​)](./u128\(__\)):
    Deserialize a UInt128 value from the Deserializer's input data buffer.
  - [u256(\_:​)](./u256\(__\)):
    Deserialize a UInt256 value from the Deserializer's input data buffer.
  - [uleb128()](./uleb128\(\)):
    Deserialize an unsigned LEB128-encoded integer from the Deserializer's input data buffer.

# Global Variables

  - [ed25519](./ed25519)
  - [multiEd25519](./multiEd25519)
  - [multiAgent](./multiAgent)
  - [client](./client):
    REST Client used for communicating with the Aptos Blockchain
  - [baseUrl](./baseUrl)
  - [restClient](./restClient)
  - [chainId](./chainId)
  - [client](./client)
  - [clientConfig](./clientConfig)
  - [baseUrl](./baseUrl)
  - [script](./script):
    Script Payload
  - [moduleBundle](./moduleBundle):
    Module Bundle Payload
  - [scriptFunction](./scriptFunction):
    Script Function Payload
  - [bool](./bool):
    Boolean Type Tag
  - [u8](./u8):
    UInt8 Type Tag
  - [u64](./u64):
    UInt64 Type Tag
  - [u128](./u128):
    UInt128 Type Tag
  - [accountAddress](./accountAddress):
    AccountAddress Type Tag
  - [signer](./signer):
    Signer Type Tag
  - [vector](./vector):
    Vector Type Tag
  - [\_struct](./_struct):
    Struct Type Tag
  - [u16](./u16):
    UInt16 Type Tag
  - [u32](./u32):
    UInt32 Type Tag
  - [u256](./u256):
    UInt256 Type Tag

# Extensions

  - [Array](./Array)
  - [BinaryFloatingPoint](./BinaryFloatingPoint)
  - [Data](./Data)
  - [String](./String)
