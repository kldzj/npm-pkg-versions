## npm-pkg-versions

> **Deprecated.** Use `npm view <package> versions --json`, or fetch `https://registry.npmjs.org/<package>` yourself. This repository is archived.

### Installation

| tool | command                               |
| ---- | ------------------------------------- |
| yarn | `yarn add npm-pkg-versions`           |
| npm  | `npm install --save npm-pkg-versions` |

### Usage

The usage of this package is very simple, as it only exports one function that you pass the packageName to. The function will return `null` if the specified package wasn't found, otherwise it will return an array of versions (strings).

```js
import listPackageVersions from 'npm-pkg-versions';

async function main() {
	const versions = await listPackageVersions('npm-pkg-versions');
	console.log(versions); // => ['0.0.0', '1.0.0', ...]
}

main().catch((err) => console.error(err));
```

---

This project was developed at [Sport-Thieme](https://sport-thieme.de/).
