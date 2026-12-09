[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / brailleEncodeChar

# Function: brailleEncodeChar()

> **brailleEncodeChar**(`ch`): `string`

Defined in: [src/braille.ts:47](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/braille.ts#L47)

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
