[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / brailleEncodeCharCode

# Function: brailleEncodeCharCode()

> **brailleEncodeCharCode**(`charCode`): `string` \| `undefined`

Defined in: [src/braille.ts:116](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/braille.ts#L116)

Encode an ASCII character code to its Braille character.
Returns `undefined` when the code is outside printable ASCII range 32–127.

## Parameters

### charCode

`number`

ASCII character code.

## Returns

`string` \| `undefined`

The Braille character, or `undefined`.
