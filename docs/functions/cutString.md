[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / cutString

# Function: cutString()

> **cutString**(`s`, `sep`): `object`

Defined in: [src/strings.ts:266](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L266)

Cut slices s around the first instance of sep,
returning the text before and after sep.
The found result reports whether sep appears in s.

## Parameters

### s

`string`

Input string.

### sep

`string`

Separator string.

## Returns

`object`

### after

> **after**: `string`

### before

> **before**: `string`

### found

> **found**: `boolean`

## Example

```ts
cut("Gopher@example.com", "@"); // { before: "Gopher", after: "example.com", found: true }
cut("Gopher", "@");             // { before: "Gopher", after: "", found: false }
cut("ab", "abc");               // { before: "ab", after: "", found: false } — sep longer than s
```
