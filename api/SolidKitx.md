# SolidKitx Component

The `<SolidKitx />` component is the main entry point for the library. It renders the canvas, nodes, and connections.

## Props

| Prop | Type | Description |
|------|------|-------------|
| `nodes` | `NodeType[]` | Array of nodes to render. |
| `connections` | `ConnectionType[]` | Array of connections between nodes. |
| `viewport` | `ViewPort` | Current viewport state (x, y, zoom). |
| `onNodesChange` | `(nodes: NodeType[]) => void` | Callback fired when nodes have moved, resized, or updated. |
| `onConnectionsChange` | `(connections: ConnectionType[]) => void` | Callback fired when connections have been created or updated. |
| `onViewportChange` | `(vp: ViewPort) => void` | Callback fired when the user pans or zooms the canvas. |
| `gridSize` | `number` | Size of the grid in pixels for snapping. Default is `30`. |
| `components` | `ComponentsType` | A map of custom components (see [Custom Nodes](../customization/CustomNodes.md) and [Toolbars](../customization/Toolbars.md)). |
| `width` | `number` | Optional width of the kit container. |
| `height` | `number` | Optional height of the kit container. |
| `class` | `string` | Optional CSS class for the kit container. |
| `children` | `JSX.Element \| ((kit: Kit) => JSX.Element)` | Children to render inside the kit container. Can be a function receiving the `Kit` object. |

## Usage

```tsx
<SolidKitx
  nodes={nodes()}
  connections={connections()}
  viewport={viewport()}
  onNodesChange={setNodes}
  onConnectionsChange={setConnections}
  onViewportChange={setViewport}
  gridSize={20}
  components={{
    "my-custom-node": MyCustomNode,
    "node-toolbar": MyNodeToolbar,
  }}
/>
```
