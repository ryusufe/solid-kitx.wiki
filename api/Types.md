# Type Definitions

## NodeType

Represents a node in the kit.

```typescript
interface NodeType<Data = any> {
  id: string;
  x: number;
  y: number;
  width: number;
  height: number;
  data?: NodeData<Data>;
  class?: string;
  style?: JSX.CSSProperties;
}
```

### NodeData

```typescript
interface NodeData<T = any> {
  label?: string;
  component?: {
    type: string;
    props?: T & { kit?: Kit; node?: NodeType };
  };
}
```
- `label`: Default label text.
- `component`: Configuration for rendering a custom component.
  - `type`: Key matching a component in the `components` prop.
  - `props`: Props to pass to the custom component.

## ConnectionType

Represents a connection between two nodes.

```typescript
interface ConnectionType {
  id: string;
  from: ConnectionNode;
  to: ConnectionNode;
  label?: string;
  class?: string;
  style?: JSX.CSSProperties;
}
```

### ConnectionNode

```typescript
interface ConnectionNode {
  id: string;
  side: "top" | "left" | "bottom" | "right";
}
```

## ViewPort

```typescript
interface ViewPort {
  x: number;
  y: number;
  zoom: number;
}
```
