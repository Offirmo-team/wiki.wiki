Voir aussi [[react]], [[enzyme]]...

## Introduction


https://jestjs.io/docs/en/getting-started




## Utilisation

### basique
Voir antisèche https://docs.google.com/spreadsheets/d/1qaRhEWk2SelW7ORe1CL1yUjyL5Jj5w9uCtqvgS9RgDg/edit#gid=0

Match objet partiel:
```js
expect((xyzMock as jest.Mock).mock.calls[0][0]).toMatchObject({
  action: 'generated',
  attributes: {
    duration: expect.any(Number),
  },
});
```


Mocker fonctions:
```js
const foo = jest.fn()
const mockCallback = jest.fn(x => 42 + x)
expect(window.parent.postMessage).toHaveBeenCalledTimes(1);
expect(window.parent.postMessage).toHaveBeenCalledWith(...
expect(window.addEventListener.mock.calls[0][0]).toEqual("message");
mockCallback.mockClear() // https://jestjs.io/docs/en/mock-function-api#mockfnmockclear
```

Mocker modules:

1. local
```js

import { sendAnalytics } from "../../utils/analytics-client";
jest.mock("../../utils/analytics-client");
expect(sendAnalytics).toHaveBeenCalledTimes(1);

// aussi
jest.mock("../../utils/logger", () => () => ({
  log: jest.fn(),
  info: jest.fn(),
  warn: jest.fn(),
  error: jest.fn()
}));
```

2. partagé
```js
const logger = {
  log: jest.fn(),
  info: jest.fn(),
  warn: jest.fn(),
  error: jest.fn()
}
export default get() => logger
```

```js
import getLogger from "../../utils/logger"
jest.mock("../../utils/logger")

expect(getLogger().error).toHave...
```

### recettes

Attendre la fin de l'event loop:
```js
function currentEventLoopEnd() {
  return new Promise(resolve => setImmediate(resolve));
}
await currentEventLoopEnd();
```

### Configuration
Create-react-app: `put the initialization code in src/setupTests.js. This file will be loaded automatically.`

### Extension
https://github.com/jest-community/jest-extended
```bash
yarn add -D jest-extended
```
```jsx
toBeString
toBeFunction
```

?
```bash
yarn add -D  jest-environment-jsdom
yarn add -D jest-environment-jsdom-global
```

### testing React
Utilisé avec [[Enzyme]] https://airbnb.io/enzyme/docs/guides/jest.html


### .each
https://itnext.io/reduce-unit-tests-boilerplate-with-jests-each-syntax-f5e48828437f?gi=e34d474b34fe


## Problèmes rencontrés

### clear cache
`./node_modules/.bin/jest --clearCache`
Also: using `--no-cache`

### Can't see the logs
`--maxWorkers=1` `--runInBand`