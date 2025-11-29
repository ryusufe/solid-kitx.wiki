
# Native Components

These components are **optional** and provide additional functionalities for enhancing the canvas experience.

## Example Usage

```tsx
<SolidKitx
  nodesStore={nodesStore}
  connectionsStore={connectionsStore}
  viewportSignal={viewportSignal}
  onNodesChange={setNodes}
  onConnectionsChange={setConnections}
  onViewportChange={setViewport}
  gridSize={20}
>
  {(kit: Kit) => (
    <>
      <BackgroundGrid
        kit={kit}
        absoluteGrid={30}
      />
      <Selector kit={kit} />
      <Controls kit={kit} />
    </>
  )}
</SolidKitx>
```

---

### BackgroundGrid

Renders a **responsive background grid** based on the `viewport` and `gridSize`.

* If using a **small `gridSize`**, it is recommended to enable `absoluteGrid` for a clearer, more visually appealing grid.

---

### Selector

Allows **multi-item selection** on the canvas when in focus mode.

* Draws a **blue selection rectangle**, which can be customized using CSS:

  * Class: `kit-selection-rect`
  * Color variable: `--selection-rgb`

---

### Controls

Provides **zooming and viewport controls**, including the ability to fit all canvas content into view.

