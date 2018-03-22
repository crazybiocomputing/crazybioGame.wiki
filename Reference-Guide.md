# 
## 1. Storyboard

### 1.1 Introduction

A mini-game is described in a single JSON file termed **storyboard.json**. This file is an array of various objects (or nodes) &mdash; defined by a unique ID &mdash; belonging to one of these five categories (called `class`, here):
- `scene`
- `item`
- `target`
- `machine`
- `sprite` (all the other cases). See [definition in Wikipedia](https://en.wikipedia.org/wiki/Sprite_(computer_graphics)).

A **storyboard.json** is thus organized as follows:

```javascript
[
  {"id":1 , "class"="scene", ...},
  {"id":5 , "class"="item", ...},
  {"id":17, "class"="target", ...},
  {"id":22, "class"="machine", ...},
  {"id":34, "class"="lockDigit[4]", ...}
]
```

### 1.2. Objects/Nodes

#### 1.2.1. Declaration

Each object is defined by a unique ID and _at minima_ contains:
- `id`: a numerical identifier.
- `class`: a class among `scene`, `item`, `target`, `machine`, and `lock`.
- `description`: A comment describing the object. Not use by the crazyBioGame Engine.
- `display`: a section defining how the object is displayed in the scene.
- `layout`: a section defining the popup window layout.
- `params`: a parameter section defining the object's behaviour. (only for `machine`)


```javascript
{
  "id": 12,
  "class":"item",
  "description": "A cup",
  "layout" : {
    "title": "A cup of coffee"
  }
}
```

#### 1.2.2. Window Layout

Except the `scene`, most of the objects are available via a user interaction (pointer click) and displayed in a popup window. The window contains a maximum of three parts:
- a `title` ( **mandatory** - a single line of text)
- a `content` section [optional]
- a `graphics` section [optional]

using the following layout.

[[images/popup.png|alt=Example of popup window]]

| Popup Layout |
|---|
| A popup contains a maximum of three sub-sections corresponding to the (i) description, (ii) content, and (iii) graphics |

and the corresponding JSON ...

```javascript
...
  "layout": {
    "title": "Description"
    "content": [
      "<h3>Content</h3>",
      "<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus volutpat bibendum egestas. ",
      "Sed euismod et tellus vel finibus. Quisque ac ipsum ut ipsum pulvinar hen.</p>"
    ],
    "graphics": {
      "path": "path/filename.png"
    }
  }
...
```

#### 1.2.3. Display

Sometimes, the objects must be displayed in the scene (with or without user interaction). 

```javascript
...
  "display": {
    "position": [100,200],
    "graphics": {
      "path": "path/filename.png"
    }
  }
...
```

#### 1.2.4. Parameters

TODO


## 2. Objects in the storyboard

### 2.1. Scene

The `scene` is composed of `children` corresponding to clickable areas. Each area is defined by two properties:
- `id` - The object identifier called when the user clicks in the area
- `click` - The area is defined as an array where the first element is the letter **"C"** (for circle) **"R"** (for rectangle) and **P** (for polygon). Depending of the geometry type, the other elements of the area is:
   - A circle `["C",x,y,radius]`
   - A rectangle `["R",x,y,width,height]`
   - A polygon `["P",x0,y0,x1,y1,..., xn,yn]`

For example, the following scene contains two circular areas calling respectively the `id` 12 and 24.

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
  "children": [
    {
      "id": 12,
      "click": ["C",100,120,20]
    },
    {
      "id": 24,
      "click": ["C",80,270,10]
    }
  ]
}
```

### 2.2. Item

The `item` is an object that can be stored in the inventory and used later in combination with a `target`.

### 2.3. Target

The `target` is an object that can interact with an `item`.

### 2.4. Machine

The `machine` is an interactive object triggering an action.

There are several sub-categories used in the mini-games:
- `lock` - Dedicated machine for exit
- `download`
- `form` - using a syntax similar to the [MOODLE Gap Fill](https://docs.moodle.org/34/en/Gapfill_question_type)

To select a sub-category of `machine`, the syntax is:
```
  "class": <category>.<sub-category>
```

In the JSON storyboard, a machine of type `download` is defined with the following syntax.

```javascript
...
  "id": 12,
  "class": "machine.download"
...
```

#### 2.4.1. Lock

The `lock` is an interactive machine waiting for a code (numerical or not) to trigger an exit (final or to another scene/room).
There are several sub-categories of `lock`used in the mini-games:

- `lockText`
- `lockNumerical`
- `lockDigit[n]` where `n` is the number of digits.
- `lockKeypad`

The property `exit` is mandatory for the `machine.lock`. This is the exit code/word.

```javascript
...
  "id": 23,
  "class": "machine.lockDigit[4]"
  "exit": 0000
...
```

#### 2.4.2. Download

This `machine` opens a popup window to download data (an image for Image Processing mini-games or a sequence in bioinformatics) that must be processed locally with dedicated softwares.

#### 2.4.3. Form

TODO

### 2.5. Sprite

In this category, we find all the other cases of object/nodes.
