[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / ReplacerString

# Class: ReplacerString

Defined in: [src/strings.ts:1528](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1528)

Replacer replaces a list of strings with replacements.
Instances are immutable after construction and can be safely reused
across multiple calls and asynchronous tasks.

## Example

```ts
const r = newReplacer("<", "&lt;", ">", "&gt;");
console.log(r.replace("<html>")); // "&lt;html&gt;"
```

## Constructors

### Constructor

> **new ReplacerString**(...`oldnew`): `Replacer`

Defined in: [src/strings.ts:1531](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1531)

#### Parameters

##### oldnew

...`string`[]

#### Returns

`Replacer`

## Methods

### replace()

> **replace**(`s`): `string`

Defined in: [src/strings.ts:1547](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1547)

Replace returns a copy of s with all replacements performed.

#### Parameters

##### s

`string`

Input string.

#### Returns

`string`

String with replacements applied.

***

### writeString()

> **writeString**(`w`, `s`): `number`

Defined in: [src/strings.ts:1576](https://github.com/wtasg/node-lib/blob/5a85390d510a4e5e694db69630905c9764ef2c6c/src/strings.ts#L1576)

WriteString writes to w the output of r.Replace(s).

#### Parameters

##### w

[`WriterString`](../interfaces/WriterString.md)

Writer to write to.

##### s

`string`

Input string.

#### Returns

`number`

Number of bytes written.
