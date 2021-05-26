Voir aussi: [[react]], [[javascript]]


https://storybook.js.org/


## Introduction
https://storybook.js.org/blog/how-to-actually-test-uis/


## Utilisation

### addons
* https://storybook.js.org/addons
  * Integrated https://github.com/storybookjs/storybook/tree/master/addons
    *  essentials and so is installed in all new Storybooks by default https://storybook.js.org/docs/react/essentials/introduction
    * controls https://github.com/storybookjs/storybook/tree/next/addons/controls
    * actions https://github.com/storybookjs/storybook/tree/master/addons/actions
    * viewport https://storybook.js.org/docs/react/essentials/viewport
      * defaults = `mobile1` = 320x568, `mobile2` = 414x896, `tablet` = 834x1112
  * To add
    * https://github.com/maraisr/storybook-addon-grid
  * 
```
'addons': [
		'@geometricpanda/storybook-addon-iframe',
		//require.resolve('storybook-addon-grid/preset'),
		'@storybook/addon-essentials',
		'@storybook/addon-links',
		'storybook-dark-mode/register',
	],


"@storybook/addon-actions": "^6",
"@storybook/addon-essentials": "^6",
"@storybook/addon-links": "^6",
"@storybook/react": "^6",
```

## Avancé


