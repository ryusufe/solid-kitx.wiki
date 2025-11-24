# Styling

`solid-kitx` comes with a default stylesheet that you should import:

```tsx
import "solid-kitx/index.css";
```

## Customizing Styles

You can override the default styles using CSS. The library uses standard CSS classes.

### Common Classes

- `.solid-kitx`: The main container.
- `.node`: The node container.
- `.node.selected`: Applied when a node is selected.
- `.connection`: The connection SVG element.
- `.connection.selected`: Applied when a connection is selected.

### Example

```css
/* Make selected nodes have a red border */
.node.selected {
  outline: 2px solid red;
}

/* Change connection color */
.connection {
  stroke: #555;
}

/* Highlight selected connection */
.connection.selected {
  stroke: blue;
  stroke-width: 3px;
}


/* Or use the custom class you provided. */
.my-special-node{
        //
}

```

## Inline Styles

You can also pass `style` and `class` properties to individual nodes and connections in their data objects.

```tsx
{
  id: "node-1",
  // ...
  style: { background: "lightblue" },
  class: "my-special-node"
}
```
