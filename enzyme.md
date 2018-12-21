Tests for [[react]] + [[jest]]

https://github.com/airbnb/enzyme
* https://djangostars.com/blog/what-and-how-to-test-with-enzyme-and-jest-full-instruction-on-react-component-testing/


## Recettes

### shallow
```jsx
import { shallow } from "enzyme";


```

### mount
```jsx
import { mount } from "enzyme";

const wrapper = mount(<ErrorBoundary name="test">Foo</ErrorBoundary>);
```

### common

Check what was rendered:
```jsx
console.log(wrapper.debug())
expect(wrapper.equals("Foo")).toBe(true)
```

Stimulate:
```jsx
wrapper.update(); ???
wrapper.find("button").simulate("click");
await currentEventLoopEnd();
expect(mock).toHaveBeenCalledTimes(1);
```

Inspect a sub component and how it was called:
```jsx
    const underlying = wrapper.find(SomeComponent);
    expect(underlying).toHaveLength(1);
    expect(underlying.prop("foo")).toEqual('bar');

const state = wrapper.state();
expect(state.foo).toBe(42);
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

## Problèmes rencontrés

### Invariant Violation: mockConstructor(...): Nothing was returned from render. This usually means a return statement is missing. Or, to render nothing, return null.
