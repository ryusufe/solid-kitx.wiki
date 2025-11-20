# Custom Nodes

You can render custom components inside nodes by using the `components` prop on `SolidKitx` and specifying the `component.type` in the node's data.

## 1. Create a Custom Component

Your component will receive the `node` and `kit` as props, along with any other props defined in `node.data.component.props`.

```tsx
// MyCustomNode.tsx
import { Component } from "solid-js";
import { NodeType, Kit } from "solid-kitx;

interface MyNodeProps {
  node: NodeType;
  kit: Kit;
  someValue?: string;
}

const MyCustomNode: Component<MyNodeProps> = (props) => {
  return (
    <div style={{ padding: "10px", background: "#eee" }}>
      <h3>{props.node.data?.label}</h3>
      <p>Value: {props.someValue}</p>
    </div>
  );
};

export default MyCustomNode;
```

## 2. Register the Component

Pass your component to the `SolidKitx` via the `components` prop. The key you use here will be the `type` identifier.

```tsx
<SolidKitx
  // ...
  components={{
    "my-node": MyCustomNode,
  }}
/>
```

## 3. Use the Component in a Node

Set the `data.component.type` to match the key you registered.

```tsx
const nodes = [
  {
    id: "node-1",
    x: 100,
    y: 100,
    width: 200,
    height: 150,
    data: {
      label: "Custom Node",
      component: {
        type: "my-node",
        props: {
          someValue: "Hello World",
        },
      },
    },
  },
];
```
