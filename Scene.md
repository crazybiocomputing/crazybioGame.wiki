### The object `scene`

The `scene` is composed of various decorative elements ( the `sprite`) and/or **clickable areas** triggering actions. These elements are described in the property `children` corresponding to an array of objects `id`.

For example, the following scene contains two **clickable** areas calling respectively the `id` 12 and 24.

```javascript
{
  "id": 1,
  "class":"scene",
  "description": "A locked room",
  "display": {
    "graphics": {
      "path": "assets/background.jpg"
    }
  },
  "children": [12,24]
}
```

### The object `scene.group`

This is a _sub-scene_ within a `scene`.
