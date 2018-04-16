## Object `sprite`

A `sprite`is the simplest object in a `scene`. It is a decorative element and do not interact with the user. In other words, we find all the other cases of object/nodes in this category. 


### The property `display`

A `sprite` is displayed as a **graphics** (image, animated GIF, video, audio, etc.) or as a **shape** ( a _clickable area_). 

Here is an example of **graphics** `sprite`.

```javascript
...
  {
    "id": 10,
    "class": "sprite", 
    "description": "Button 1", 
    "display": {
      "graphics": {
        "path": "assets/button01.png",
        "position": [520,514]
      }
    }
  }, 
...
```
And the following **shape** `sprite` is defined as a circle-shaped clickable area of radius <kbd>40</kbd> and of center (<kbd>100</kbd> , <kbd>200</kbd>).

```javascript
...
  {
    "id": 11,
    "class": "sprite", 
    "description": "Circle 1", 
    "display": {
      "shape": {
        "type": "Circle",
        "data": [100,200,40]
      }
    }
  }, 
...
```

A **shape** `sprite` is defined as:

- A circle
- A rectangle
- A polygon

### The property `target` of a **shape** `sprite`

The **shape** `sprite` &mdash; unlike the **graphics** `sprite` &mdash; can listen user events. The property `target` describes the action triggered by a user interaction &mdash; a _click_ &mdash; with or without the combination of an `item`. When **clicked**, the `target` triggers the display of **new** object(s) in the parent `scene`.

In the example below, a `target`of `id` <kbd>10</kbd> is displayed &mdash; by default &mdash; and when it is clicked, it adds a new object (`id` <kbd>110</kbd>) in the parent `scene`.

```javascript
...
  {
    "id": 11,
    "class": "sprite", 
    "description": "Circle 1", 
    "display": {
      "shape": {
        "type": "Circle",
        "data": [100,200,40]
      }
    },
    "target" : {
      "if": "click",
      "then": [
        "new_nodes": [110]
      ]
  }, 
...
```

### Property `features`

#### Sub-property `click`

By default, the **clickable** area of the `target` corresponds to a rectangular area covering the background image. However, you can define a specific area like a circle, rectangle, and a polygon.




