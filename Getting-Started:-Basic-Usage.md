# Basic Usage

Here is a simple example of how to use `SolidKitx` in your application.

```tsx
import { createStore, Component } from "solid-js";
import { SolidKitx, ConnectionType, NodeType, ViewPort } from "solid-kitx";
import "solid-kitx/index.css";

const App: Component = () => {
  const nodesStore = createStore<NodeType[]>([
    {
      id: "node-1",
      x: 100,
      y: 100,
      width: 150,
      height: 100,
      data: { label: "Node 1" },
    },
    {
      id: "node-2",
      x: 400,
      y: 200,
      width: 150,
      height: 100,
      data: { label: "Node 2" },
    },
  ]);

  const connectionsStore = createStore<ConnectionType[]>([
    {
      id: "connection-1",
      from: { id: "node-1", side: "right" },
      to: { id: "node-2", side: "left" },
    },
  ]);

  const onNodesChange = () => {
        // save in db
  }
  const onConnectionsChange = () => {
        // save in db
  }
  const onViewportChange = () => {
        //
  }

  const viewportSignal = createSignal<ViewPort>({ x: 0, y: 0, zoom: 1 });

  return (
    <div style={{ width: "100vw", height: "100vh" }}>
      <SolidKitx
        nodesStore={nodesStore}
        connectionsStore={connectionsStore}
        viewportSignal={viewportSignal}
        onNodesChange={onNodesChange}
        onConnectionsChange={onConnectionsChange}
        onViewportChange={onViewportChange}
      />
    </div>
  );
};

export default App;
```

## Key Concepts

1.  **NodesStore**: Array of objects defining the position and data of each node.
2.  **ConnectionsStore**: Array of objects defining the links between nodes.
3.  **ViewportSignal**: State for panning and zooming (x, y, zoom).
4.  **Event Handlers**: Callbacks to update the state when the kit changes.
