[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / splitSeqString

# Function: splitSeqString()

> **splitSeqString**(`s`, `sep`): `Generator`\<`string`, `void`, `unknown`\>

Defined in: [src/strings.ts:863](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L863)

SplitSeq returns an iterator over all substrings of s separated by sep.
If sep is empty, SplitSeq splits after each UTF-8 sequence.

## Parameters

### s

`string`

Input string.

### sep

`string`

Separator string.

## Returns

`Generator`\<`string`, `void`, `unknown`\>

Iterator over substrings.
