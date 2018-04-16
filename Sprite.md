## Object `sprite`

A `sprite` is the simplest object in a `scene`. In its simplest definition, it is a decorative element but it also may have basic interaction with the user. 

### Identity Properties

Like the other objects, a `sprite` is defined by its:

- `id`- A unique number specific of the object.
- `class`- The object type. Here is **sprite**.
- `description`- Few words describing the object.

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
        "position": [520,514],
        "width": 80,
        "height": 40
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
### The property `display`.`graphics`
A media &mdash; aka asset &mdash; is defined by its:

- `path` Filename of the asset.
- `width` Asset width.
- `height` Asset height.
- `position` XY-coordinates of the top left corner of the asset in the parent `scene`.

### The property `display`.`shape`

A **shape** `sprite` is defined as:

- A circle
- A rectangle
- A polygon

### The property `target`

The `sprite` can listen user events. The property `target` describes the action triggered by a user interaction &mdash; a _click_ &mdash; with or without the combination of an `item`. When **clicked**, the `target` triggers the display of **new** object(s) in the parent `scene`.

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
The **clickable area* corresponds to the area covered by the `shape` or the `graphics` area.

#### Sub-property `if`

#### Sub-property `then`

An array of various actions 

- Property `new_nodes`
- Property `del_nodes`

### Property `features`

#### Sub-property `click`

By default, the **clickable** area of the `target` corresponds to a rectangular area covering the background image. However, you can define a specific area like a circle, rectangle, and a polygon.




