[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / cutSuffixString

# Function: cutSuffixString()

> **cutSuffixString**(`s`, `suffix`): `object`

Defined in: [src/strings.ts:305](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L305)

CutSuffix returns s without the provided ending suffix string
and reports whether it found the suffix.

## Parameters

### s

`string`

Input string.

### suffix

`string`

Suffix to remove.

## Returns

`object`

### before

> **before**: `string`

### found

> **found**: `boolean`

## Example

```ts
cutSuffix("Gopher", "er"); // { before: "Goph", found: true }
cutSuffix("Gopher", "X");  // { before: "Gopher", found: false }
cutSuffix("ab", "abc");    // { before: "ab", found: false } — suffix longer than s
```
