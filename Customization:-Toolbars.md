# Toolbars

You can provide custom toolbars that appear when a node or connection is selected.

## Node Toolbar

To create a node toolbar, register a component with the key `"node-toolbar"`.

```tsx
// NodeToolbar.tsx
import { Component } from "solid-js";
import { NodeToolbarProps } from "solid-kitx";

const NodeToolbar: Component<NodeToolbarProps> = ({ node, kit }) => {
  const deleteNode = () => {
    const currentNodes = kit.nodes;
    kit.setNodes(currentNodes.filter((n) => n.id !== node.id));
    kit.updateNodes();
  };

  return (
    <div style={{ display: "flex", gap: "5px" }}>
      <button onClick={deleteNode}>Delete</button>
    </div>
  );
};
```

Register it:

```tsx
<SolidKitx
  // ...
  components={{
    "node-toolbar": NodeToolbar,
  }}
/>
```

## Connection Toolbar

Similarly, use the key `"connection-toolbar"` for connections.

```tsx
// ConnectionToolbar.tsx
import { Component } from "solid-js";
import { ConnectionToolbarProps } from "solid-kitx";

const ConnectionToolbar: Component<ConnectionToolbarProps> = ({ connection, kit }) => {
  return (
    <button onClick={() => console.log("Connection selected:", connection.id)}>
      Log ID
    </button>
  );
};
```

Register it:

```tsx
<SolidKitx
  // ...
  components={{
    "connection-toolbar": ConnectionToolbar,
  }}
/>
```
