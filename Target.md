
## The object `Target`

The `target` is an object waiting for a user interaction &mdash; a _click_ &mdash; with or without the combination of an `item`. When **clicked**, the `target` triggers the display of **new** object(s) in the parent `scene`.

In the example below, a `target`of `id` <kbd>10</kbd> is displayed &mdash; by default &mdash; and when it is clicked, it adds a new object (`id` <kbd>110</kbd>) in the parent `scene`.

```javascript
...
  {
    "id": 10,
    "class": "target", 
    "description": "Button 1", 
    "display": {
      "graphics": {
        "path": "assets/button01.png",
        "position": [520,514]
      }
    },
    "new_nodes": [110]
  }, 
...
```

### Property `Params`

#### Sub-property `click`

By default, the **clickable** area of the `target` corresponds to a rectangular area covering the background image. However, you can define a specific area like a circle, rectangle, and a polygon.



