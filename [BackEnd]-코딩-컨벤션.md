### Import

```tsx
// Good: choose between two options as appropriate (see below).
import * as ng from '@angular/core';
import {Foo} from './foo';

// Only when needed: default imports.
import Button from 'Button';

// Sometimes needed to import libraries for their side effects:
import 'jasmine';
import '@polymer/paper-button';

// import paths
import {Symbol1} from 'path/from/root';
import {Symbol2} from '../parent/file';
import {Symbol3} from './sibling';
```

### Export

```tsx
// Use named exports:
export class Foo { ... }

export const SOME_CONSTANT = ...
export function someHelpfulFunction()
export class Foo {
  // only class stuff here
}

// Do not use default exports:
export default class Foo { ... } // BAD!
```


### Error handling
```ts
// Use new Error
throw new Error('Foo is not a valid bar.');

// Do not use Error
throw Error('Foo is not a valid bar.');

// When catching errors, code should assume that all thrown errors are instances of Error.
function assertIsError(e: unknown): asserts e is Error {
  if (!(e instanceof Error)) throw new Error("e is not an Error");
}

try {
  doSomething();
} catch (e: unknown) {
  // All thrown errors must be Error subtypes. Do not handle
  // other possible values unless you know they are thrown.
  assertIsError(e);
  displayError(e.message);
  // or rethrow:
  throw e;
}
​```

### Equality checks

```ts
// Use triple equals '===' '!=='. Not double equality operatiors
// Do not use double
if (foo == 'bar' || baz != bam) {
  // Hard to understand behaviour due to type coercion.
}

// Use this
if (foo === 'bar' || baz !== bam) {
  // All good here.
}

// Exception: Comparisons to the literal null value may use the == and != operators to cover both null and undefined values.
if (foo == null) {
  // Will trigger when foo is null or undefined.
}
```

### Rules by identifier type

Style | Category
-- | --
UpperCamelCase | class / interface / type / enum / decorator / type parameters / component functions in TSX / JSXElement type parameter
lowerCamelCase | variable / parameter / function / method / property / module alias
CONSTANT_CASE | global constant values, including enum values. See https://google.github.io/styleguide/tsguide.html#identifiers-constants below.
#ident | private identifiers are never used.


### Constants

```tsx
// Immutable -> CONSTANT_CASE
const UNIT_SUFFIXES = {
  'milliseconds': 'ms',
  'seconds': 's',
};

// 함수 내에서 선언된 지역 변수 또는 함수 안에 중첩된 클래스의 정적 필드) 해당 값은 lowerCamelCase를 사용해야 합니다.
// 모듈 수준에서 선언된 심볼, 모듈 수준 클래스의 정적 필드 및 모듈 수준 열거 형의 값만 CONST_CASE를 사용할 수 있습니다. 
class Foo {
  private static readonly MY_SPECIAL_NUMBER = 5;

  bar() {
    return 2 * Foo.MY_SPECIAL_NUMBER;
  }
}
```

### Any

- 가급적 사용금지

### Node.js
- Version : [Node v20.9.0(LTS)](https://nodejs.org/en/blog/release/v20.9.0)
- lint
```ts
module.exports = {
  parser: '@typescript-eslint/parser',
  parserOptions: {
    project: 'tsconfig.json',
    tsconfigRootDir: __dirname,
    sourceType: 'module',
  },
  plugins: ['@typescript-eslint/eslint-plugin'],
  extends: [
    'plugin:@typescript-eslint/recommended',
    'plugin:prettier/recommended',
  ],
  root: true,
  env: {
    node: true,
    jest: true,
  },
  ignorePatterns: ['.eslintrc.js'],
  rules: {
    '@typescript-eslint/interface-name-prefix': 'off',
    '@typescript-eslint/explicit-function-return-type': 'off',
    '@typescript-eslint/explicit-module-boundary-types': 'off',
    '@typescript-eslint/no-explicit-any': 'off',
  },
};
```
- tsconfig
```json
{
  "compilerOptions": {
    "module": "commonjs",
    "declaration": true,
    "removeComments": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "allowSyntheticDefaultImports": true,
    "target": "ES2021",
    "sourceMap": true,
    "outDir": "./dist",
    "baseUrl": "./",
    "incremental": true,
    "skipLibCheck": true,
    "strictNullChecks": true,
    "noImplicitAny": true,
    "strictBindCallApply": true,
    "forceConsistentCasingInFileNames": true,
    "noFallthroughCasesInSwitch": true
  }
}
```