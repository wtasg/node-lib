[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / lastIndexFuncString

# Function: lastIndexFuncString()

> **lastIndexFuncString**(`s`, `f`): `number`

Defined in: [src/strings.ts:616](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L616)

LastIndexFunc returns the index into s of the last Unicode code point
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

Index of last matching character, or -1.
