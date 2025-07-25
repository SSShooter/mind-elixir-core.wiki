## 1.0.0

Data should be passed to init(), not options.

```javascript
import MindElixir, { E } from 'mind-elixir'
import example from 'mind-elixir/dist/example1'

let mind = new MindElixir(options)

mind.install(plugin) // install your plugin

// create new map data
const data = MindElixir.new('new topic')
// or `example`
// or the data return from `.getAllData()`
mind.init(data) // <--- HERE
```

## 2.0.0

Remove Node menu from mind-elixir-core.

Remove `updateNodeTags`, `updateNodeIcons`, `updateNodeHyperLink`. Use `updateNodeStyle` instead.

Options changes:

```
primaryLinkStyle => mainLinkStyle
primaryNodeVerticalGap => mainNodeVerticalGap 
primaryNodeHorizontalGap => mainNodeHorizontalGap
```

Rename custom tags:

- `grp` -> `me-wrapper`
- `t` -> `me-parent`
- `children` -> `me-children`
- `tpc` -> `me-tpc`
- etc.

Rename methods:

- `getAllData` -> `getData`

## 3.0.0

Options removed:

```
mainNodeVerticalGap: 15, // default 25
mainNodeHorizontalGap: 15, // default 65
```

Instead, you can just adjust css style of `.map-container me-main > me-wrapper`.

Use `MindElixir.E` instead of `import { E } from 'mind-elixir'`

## 4.0.0

Data Migration:

```javascript
db.maps.find({}).forEach((doc) => {
  if (doc.content.linkData) {
    doc.content.arrows = []
    for (let key in doc.content.linkData) {
      const item = doc.content.linkData[key]
      doc.content.arrows.push(item)
    }
    delete doc.content.linkData
    db.maps.updateOne({ _id: doc._id }, { $set: { content: doc.content } })
  }
})
```

API updates:

- [v3](https://github.com/SSShooter/mind-elixir-core/blob/fcbc560035bf42091afd7137c20888b43613932b/api/mind-elixir.api.md)
- [v4](https://github.com/SSShooter/mind-elixir-core/blob/91b5a44a0fa7b3df1b0334302300ea086450d2b9/api/mind-elixir.api.md)

## 5.0.0

- Move scroll-based movement to transition-based movement
- `Summary.text` -> `Summary.label`
- Remove `getDataMd()`
- MindElixir.dragMoveHelper -> instance.dragMoveHelper
- Remove `unselectNode()`
- Remove `selectNode` event, use `selectNodes` event instead
- Remove `removeNode()`
- `node.style.fontSize`: use string instead of number which means you should add `px` to the end
- Use `instance.findEl` instead of `MindElixir.E` to get a node element
- CSS file is separated from JS file, you need to import it manually
  - If using a bundler with CSS support: `import "mind-elixir/style.css";`
  - If using a CDN you can add to your CSS file: `@import "https://cdn.jsdelivr.net/npm/mind-elixir@^5.0.0/dist/style.css";`
