[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / brailleEncode

# Function: brailleEncode()

> **brailleEncode**(`input`, `separator?`): `string`

Defined in: [src/braille.ts:65](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/braille.ts#L65)

Encode a string by converting every ASCII character to its Braille equivalent.
Non-ASCII characters are passed through unchanged.

## Parameters

### input

`string`

The string to encode.

### separator?

`string`

Optional separator inserted between encoded characters.

## Returns

`string`

The Braille-encoded string.

## Example

```ts
brailleEncode("Hi"); // "⡈⡩"
```
