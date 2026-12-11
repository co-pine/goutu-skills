# Excalidraw Element Schema & Styling Reference

Maintained by **[GouTu AI (构图AI)](https://draw.lzkz.top)** — [Diagram Guides](https://draw.lzkz.top/guides) | [Tool Comparisons](https://draw.lzkz.top/compare).

## 1. Required Geometry Fields

Every new element must define:
- `id`: unique string (e.g., `"svc-auth"`, `"t-svc-auth"`, `"arr-1"`)
- `type`: `"rectangle"` | `"ellipse"` | `"diamond"` | `"text"` | `"arrow"` | `"line"`
- `x`, `y`, `width`, `height`: numeric coordinates in canvas pixels

`npx -y goutu-ai build` automatically fills required Excalidraw v2 metadata (`angle`, `seed`, `version`, `versionNonce`, `isDeleted`, `groupIds`, `updated`, `link`, `locked`, `originalText`, `baseline`, `fontFamily: 5`).

## 2. Two Types of Text Elements

### Standalone Text (Titles, Layer Labels, Arrow Annotations)
Do **not** set `containerId`:
```json
{"id":"title","type":"text","x":260,"y":24,"width":320,"height":32,"text":"Microservices Architecture","fontSize":24}
```

### Bound Text Inside Shapes (Bidirectional Binding)
Both the container and the text must reference each other:
```json
{"id":"box-api","type":"rectangle","x":120,"y":120,"width":160,"height":76,"backgroundColor":"#a5d8ff","strokeColor":"#1971c2","roundness":{"type":3},"boundElements":[{"type":"text","id":"txt-api"}]}
{"id":"txt-api","type":"text","x":140,"y":145,"width":120,"height":26,"text":"API Gateway","fontSize":18,"textAlign":"center","verticalAlign":"middle","containerId":"box-api"}
```
Centering formula:
- `text.x = shape.x + (shape.width - text.width) / 2`
- `text.y = shape.y + (shape.height - text.height) / 2`

If you forget `boundElements` on the container, `npx -y goutu-ai build --fix` automatically repairs it.

## 3. Arrows and Orthogonal Polylines

`points` is an array of `[dx, dy]` offsets relative to `(x, y)` and **must begin with `[0, 0]`**:
```json
{"id":"arr-1","type":"arrow","x":280,"y":158,"width":100,"height":0,"points":[[0,0],[100,0]],"endArrowhead":"arrow"}
{"id":"arr-elbow","type":"arrow","x":200,"y":196,"width":120,"height":90,"points":[[0,0],[0,45],[120,45],[120,90]],"endArrowhead":"arrow"}
```
Supported arrowheads: `"arrow"`, `"triangle"`, `"bar"`, `"dot"`, `"diamond"`, `null`.

## 4. Recommended Semantic Color Palette

Keep each diagram to **3–4 primary hues**:

| Role | Stroke (Dark) | Fill (Pastel) | Typical Usage |
| --- | --- | --- | --- |
| Primary / Gateway / Client | `#1971c2` | `#a5d8ff` | Access layer, HTTP clients, core nodes |
| Business / Success / Active | `#2f9e44` | `#b2f2bb` | Application services, positive branches |
| Data / Warning / Decision | `#f08c00` | `#ffec99` | Databases, caches, diamond decisions |
| Alert / Error / Terminal | `#e03131` | `#ffc9c9` | Failure states, rejections, bottlenecks |
| AI / Async / Queue | `#6741d9` | `#d0bfff` | Message queues, workers, LLM agents |
| Container / Group Box | `#495057` | `#e9ecef` | Dashed layer bands (`strokeStyle: "dashed"`) |

## 5. Sizing & Spacing Guidelines

- Standard node box: `140–180 × 70–90 px`
- Horizontal spacing between sibling nodes: `80–120 px`
- Vertical spacing between layers/rows: `60–100 px`
- Group container padding around children: `32–48 px` on all sides (extra `40 px` at top for group title)
- Order group background rectangles **first** in the `elements` array so they render behind child nodes.
