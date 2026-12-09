[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / containsFuncString

# Function: containsFuncString()

> **containsFuncString**(`s`, `f`): `boolean`

Defined in: [src/strings.ts:201](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L201)

ContainsFunc reports whether any Unicode code point r in s satisfies f(r).

## Parameters

### s

`string`

Input string.

### f

(`_ch`) => `boolean`

Predicate function receiving each character.

## Returns

`boolean`

True if any character satisfies f.

## Example

```ts
containsFunc("hello", ch => ch === "e"); // true
containsFunc("hello", ch => ch === "z"); // false
containsFunc("", () => true);            // false — empty string has no chars
```
