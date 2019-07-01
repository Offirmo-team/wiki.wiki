Tests for [[react]] + [[jest]]

https://github.com/airbnb/enzyme
* https://djangostars.com/blog/what-and-how-to-test-with-enzyme-and-jest-full-instruction-on-react-component-testing/


## Recettes

### Typescript
...

### shallow
```jsx
import { shallow } from "enzyme";

class ShallowWrapper<P = {}, S = {}, C = Component>

export function shallow<C extends Component, P = C['props'], S = C['state']>(node: ReactElement<P>, options?: ShallowRendererProps): ShallowWrapper<P, S, C>;
export function shallow<P>(node: ReactElement<P>, options?: ShallowRendererProps): ShallowWrapper<P, any>;
export function shallow<P, S>(node: ReactElement<P>, options?: ShallowRendererProps): ShallowWrapper<P, S>;
```

### mount
```jsx
import { mount } from "enzyme";

const wrapper = mount(<ErrorBoundary name="test">Foo</ErrorBoundary>);

export function mount<C extends Component, P = C['props'], S = C['state']>(node: ReactElement<P>, options?: MountRendererProps): ReactWrapper<P, S, C>;
export function mount<P>(node: ReactElement<P>, options?: MountRendererProps): ReactWrapper<P, any>;
export function mount<P, S>(node: ReactElement<P>, options?: MountRendererProps): ReactWrapper<P, S>;
```

### find
```
find<P2>(component: ComponentClass<P2>): ShallowWrapper<P2, any>;
find<P2>(statelessComponent: StatelessComponent<P2>): ShallowWrapper<P2, never>;
find(props: EnzymePropSelector): ShallowWrapper<any, any>;
find(selector: string): ShallowWrapper<HTMLAttributes, any>;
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
