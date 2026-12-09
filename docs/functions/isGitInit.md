[**@wtasnorg/node-lib**](../README.md)

***

[@wtasnorg/node-lib](../README.md) / isGitInit

# Function: isGitInit()

> **isGitInit**(`dirPath?`, `fs?`): `boolean`

Defined in: [src/git.ts:32](https://github.com/wtasg/node-lib/blob/39ad7d8e4e34198e47f4ea400be9359fa9965626/src/git.ts#L32)

Check whether a `.git` directory exists at the given path,
indicating the directory is (or is inside) a Git repository.

## Parameters

### dirPath?

`string`

Directory to check (defaults to `process.cwd()`).

### fs?

[`GitFsDependency`](../interfaces/GitFsDependency.md)

Injectable filesystem dependency (defaults to Node `fs.existsSync`).

## Returns

`boolean`

`true` when a `.git` entry exists.

## Example

```ts
import { isGitInit } from "@wtasnorg/node-lib/git";

isGitInit("/my/project"); // true or false
```
