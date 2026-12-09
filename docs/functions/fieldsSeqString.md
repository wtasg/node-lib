[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / fieldsSeqString

# Function: fieldsSeqString()

> **fieldsSeqString**(`s`): `Generator`\<`string`, `void`, `unknown`\>

Defined in: [src/strings.ts:432](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/strings.ts#L432)

FieldsSeq returns an iterator over substrings of s, split around each
instance of one or more consecutive white space characters.

## Parameters

### s

`string`

Input string.

## Returns

`Generator`\<`string`, `void`, `unknown`\>

Iterator over whitespace-separated fields.
