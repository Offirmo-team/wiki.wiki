Tests for [[react]] + [[jest]]

https://github.com/airbnb/enzyme

Voir aussi:
* https://facebook.github.io/react/docs/test-utils.html
* https://github.com/jamiebuilds/react-markers


## Recettes

### shallow
```jsx
let renderer = ReactTestUtils.createRenderer()
renderer.render(<ActionsMenu {...props} />)
const root = renderer.getRenderOutput()

popover = root.props.children,
menu = root.props.children.props.children

expect(
  ReactTestUtils.isElementOfType(popover, MaterialUIPopover)
).to.be.true
````

### mount
```

```

### common

```
```
