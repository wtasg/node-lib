[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / fieldsFuncSeqString

# Function: fieldsFuncSeqString()

> **fieldsFuncSeqString**(`s`, `f`): `Generator`\<`string`, `void`, `unknown`\>

Defined in: [src/strings.ts:404](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L404)

FieldsFuncSeq returns an iterator over substrings of s split around
runs of code points satisfying f(c).

## Parameters

### s

`string`

Input string.

### f

(`_ch`) => `boolean`

Predicate; split at runs of characters satisfying f.

## Returns

`Generator`\<`string`, `void`, `unknown`\>

Iterator over fields.
