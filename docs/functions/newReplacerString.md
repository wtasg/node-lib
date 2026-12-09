[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / newReplacerString

# Function: newReplacerString()

> **newReplacerString**(...`oldnew`): [`ReplacerString`](../classes/ReplacerString.md)

Defined in: [src/strings.ts:1591](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1591)

NewReplacer returns a new Replacer from a list of old, new string pairs.
Replacements are performed in the order they appear in the target string,
without overlapping matches.

## Parameters

### oldnew

...`string`[]

Alternating old/new string pairs.

## Returns

[`ReplacerString`](../classes/ReplacerString.md)

A new Replacer.
