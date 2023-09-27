Voir aussi [[react]], [[enzyme]]...

## Introduction


https://jestjs.io/docs/en/getting-started




## Utilisation

### basique
Voir antisèche https://docs.google.com/spreadsheets/d/1qaRhEWk2SelW7ORe1CL1yUjyL5Jj5w9uCtqvgS9RgDg/edit#gid=0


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
Voir Lepton / https://gist.github.com/Offirmo/eb5f3a8da5717d4a99c5bb85a7d3f459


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
yarn add -D  jest-environment-jsdom-global
```


### .each
https://itnext.io/reduce-unit-tests-boilerplate-with-jests-each-syntax-f5e48828437f?gi=e34d474b34fe


## Problèmes rencontrés

### clear cache
`./node_modules/.bin/jest --clearCache`
Also: using `--no-cache`

### Can't see the logs
`--maxWorkers=1` `--runInBand`