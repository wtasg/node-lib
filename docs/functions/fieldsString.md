[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / fieldsString

# Function: fieldsString()

> **fieldsString**(`s`): `string`[]

Defined in: [src/strings.ts:358](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L358)

Fields splits the string s around each instance of one or more consecutive
white space characters, returning an array of substrings.
If s contains only white space, an empty array is returned.

## Parameters

### s

`string`

Input string.

## Returns

`string`[]

Array of whitespace-separated fields.
