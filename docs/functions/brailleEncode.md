[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / brailleEncode

# Function: brailleEncode()

> **brailleEncode**(`input`, `separator?`): `string`

Defined in: [src/braille.ts:65](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/braille.ts#L65)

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
