[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / brailleEncodeCharCode

# Function: brailleEncodeCharCode()

> **brailleEncodeCharCode**(`charCode`): `string` \| `undefined`

Defined in: [src/braille.ts:116](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/braille.ts#L116)

Encode an ASCII character code to its Braille character.
Returns `undefined` when the code is outside printable ASCII range 32–127.

## Parameters

### charCode

`number`

ASCII character code.

## Returns

`string` \| `undefined`

The Braille character, or `undefined`.
