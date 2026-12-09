[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / brailleEncodeChar

# Function: brailleEncodeChar()

> **brailleEncodeChar**(`ch`): `string`

Defined in: [src/braille.ts:47](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/braille.ts#L47)

Encode a single ASCII character into its Braille equivalent.
Non-ASCII characters are returned unchanged.

## Parameters

### ch

`string`

A single character.

## Returns

`string`

The Braille-encoded character, or the original if not ASCII.

## Example

```ts
brailleEncodeChar("A"); // "⡁"
brailleEncodeChar("€"); // "€"
```
