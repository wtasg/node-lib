[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / cutPrefixString

# Function: cutPrefixString()

> **cutPrefixString**(`s`, `prefix`): `object`

Defined in: [src/strings.ts:286](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L286)

CutPrefix returns s without the provided leading prefix string
and reports whether it found the prefix.

## Parameters

### s

`string`

Input string.

### prefix

`string`

Prefix to remove.

## Returns

`object`

### after

> **after**: `string`

### found

> **found**: `boolean`

## Example

```ts
cutPrefix("Gopher", "Go"); // { after: "pher", found: true }
cutPrefix("Gopher", "X");  // { after: "Gopher", found: false }
cutPrefix("ab", "abc");    // { after: "ab", found: false } — prefix longer than s
```
