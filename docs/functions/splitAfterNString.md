[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / splitAfterNString

# Function: splitAfterNString()

> **splitAfterNString**(`s`, `sep`, `n`): `string`[]

Defined in: [src/strings.ts:844](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L844)

SplitAfterN slices s into substrings after each instance of sep and
returns a slice of those substrings.
The count n determines the number of substrings to return.

## Parameters

### s

`string`

Input string.

### sep

`string`

Separator string.

### n

`number`

Maximum number of substrings.

## Returns

`string`[]

Array of substrings including separator.
