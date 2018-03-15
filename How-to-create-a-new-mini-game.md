# 
## 1. Storyboard

A mini-game is described in a single JSON file termed **storyboard.json**. This file is an array of various objects belonging to one of these five categories (called `class`, here):
- scene
- item
- target
- machine
- lock

Each object is defined by a unique ID and _at minima_ contains:
- a numerical identifier
- a class 
- a description
- a graphics section


```javascript
{
  "id": 12,
  "class":"item",
  "description": "A cup of coffee",
  "graphics": {
    "path": "assets/coffeecup.jpg"
  }
}
```

Except the `scene`, all the objects are displayed in a popup window containing a maximum of three parts:
- a description ( **mandatory** - a single line of text)
- an optional content section 
- an optional image 

using the following layout.

[[images/popup.png|alt=Example of popup window]]

| Popup Layout |
|---|
| A popup contains a maximum of three sub-sections corresponding to the (i) description, (ii) content, and (iii) graphics |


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
  "graphics": {
    "path": "assets/background.jpg"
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
- `download`
- `form` - using a syntax similar to the [MOODLE Gap Fill](https://docs.moodle.org/34/en/Gapfill_question_type)

#### 2.4.1. download

This `machine` opens a popup window to download data (an image for Image Processing mini-games or a sequence in bioinformatics) that must be processed locally with dedicated softwares.

### 2.5. Lock

The `lock` is an interactive object waiting for a code (numerical or not) to trigger an action. Most of the time, this is the final exit.
There are several sub-categories used in the mini-games:

- textfield
- numerical
- digitlock[n] where `n` is the number of digits.
- keypad

