[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / encode58

# Function: encode58()

> **encode58**(`input`, `charset?`): `string`

Defined in: [src/base58.ts:72](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/base58.ts#L72)

Encode a string to Base58.

## Parameters

### input

`string`

The string to encode.

### charset?

`"bitcoin"` \| `"flickr"` \| `"ripple"` = `"bitcoin"`

The charset variant to use (default: "bitcoin").

## Returns

`string`

The Base58 encoded string.

## Example

```typescript
import { encode58 } from "./base58.js";

encode58("Hello World");
// => "JxF12TrwUP45BMd"

encode58("Hello World", "flickr");
// => "jXf12sRWto45bmD"
```
