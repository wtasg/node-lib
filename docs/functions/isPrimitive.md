[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / isPrimitive

# Function: isPrimitive()

> **isPrimitive**(`val`): `boolean`

Defined in: [src/primitive.ts:22](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/primitive.ts#L22)

Check whether a value is a JavaScript primitive
(`null`, `boolean`, `number`, `string`, `symbol`, `bigint`, or `undefined`).

## Parameters

### val

`unknown`

The value to test.

## Returns

`boolean`

`true` when `val` is a primitive.

## Example

```ts
isPrimitive(42);        // true
isPrimitive("hello");   // true
isPrimitive({});         // false
isPrimitive(null);       // true
```
