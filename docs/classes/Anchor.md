[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / Anchor

# Class: Anchor

Defined in: [src/anchor.ts:32](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/anchor.ts#L32)

A simple builder for an HTML `<a>` element.

Both `href` and `text` are HTML-escaped in `toString()` output.

## Example

```ts
const link = new Anchor("https://example.com", "Example");
link.toString(); // '<a href="https://example.com">Example</a>'
```

## Constructors

### Constructor

> **new Anchor**(`href?`, `text?`): `Anchor`

Defined in: [src/anchor.ts:36](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/anchor.ts#L36)

#### Parameters

##### href?

`string` = `"#"`

##### text?

`string` = `"#"`

#### Returns

`Anchor`

## Properties

### href

> **href**: `string`

Defined in: [src/anchor.ts:33](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/anchor.ts#L33)

***

### text

> **text**: `string`

Defined in: [src/anchor.ts:34](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/anchor.ts#L34)

## Methods

### toString()

> **toString**(): `string`

Defined in: [src/anchor.ts:41](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/anchor.ts#L41)

#### Returns

`string`
