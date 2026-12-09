[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / indexFuncString

# Function: indexFuncString()

> **indexFuncString**(`s`, `f`): `number`

Defined in: [src/strings.ts:528](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L528)

IndexFunc returns the index into s of the first Unicode code point
satisfying f(c), or -1 if none do.

## Parameters

### s

`string`

Input string.

### f

(`_ch`) => `boolean`

Predicate function.

## Returns

`number`

Index of first matching character, or -1.
