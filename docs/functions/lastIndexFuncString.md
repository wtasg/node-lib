[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / lastIndexFuncString

# Function: lastIndexFuncString()

> **lastIndexFuncString**(`s`, `f`): `number`

Defined in: [src/strings.ts:614](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/strings.ts#L614)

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
