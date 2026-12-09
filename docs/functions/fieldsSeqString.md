[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / fieldsSeqString

# Function: fieldsSeqString()

> **fieldsSeqString**(`s`): `Generator`\<`string`, `void`, `unknown`\>

Defined in: [src/strings.ts:434](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L434)

FieldsSeq returns an iterator over substrings of s, split around each
instance of one or more consecutive white space characters.

## Parameters

### s

`string`

Input string.

## Returns

`Generator`\<`string`, `void`, `unknown`\>

Iterator over whitespace-separated fields.
