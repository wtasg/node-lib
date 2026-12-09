[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / encode32

# Function: encode32()

> **encode32**(`input`, `charset?`): `string`

Defined in: [src/base32.ts:81](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/base32.ts#L81)

Encode a string to Base32.

## Parameters

### input

`string`

The string to encode.

### charset?

`"rfc4648"` \| `"hex"` \| `"crockford"` = `"rfc4648"`

The charset variant to use (default: "rfc4648").

## Returns

`string`

The Base32 encoded string.

## Example

```typescript
import { encode32 } from "./base32.js";

encode32("Hello");
// => "JBSWY3DP"

encode32("test", "hex");
// => "EHMP6SS="
```
