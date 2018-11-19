Tests for [[react]] + [[jest]]

https://github.com/airbnb/enzyme

## Recettes

### shallow
```jsx
import { shallow } from "enzyme";

const wrapper = await mount(<ErrorBoundary name="test">Foo</ErrorBoundary>);

console.log(wrapper.debug())
expect(wrapper.equals("Foo")).toBe(true)

const state = wrapper.state();
expect(state.foo).toBe(42);
```

### mount
```jsx
import { mount } from "enzyme";


```

### common

```jsx
page.update();
await page.find("button").simulate("click");
await currentEventLoopEnd();
expect(mock).toHaveBeenCalledTimes(1);
```

## Voir aussi
* https://facebook.github.io/react/docs/test-utils.html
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

* https://github.com/jamiebuilds/react-markers
