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

Except the `scene`, all the objects are displayed in a popup window containing three parts:
- a description ( a single line of text)
- an optional content section 
- an optional image 

using the following layout.


[[images/popup.png|alt=Example of popup window]]

| Popup Layout |
|---|
| A popup contains (i) description, (ii) content, and (iii) graphics |
|[[images/popup.png|alt=Example of popup window]]|

## 2. Objects in the storyboard

### 2.1. Scene

The `scene` is composed of `children` corresponding to clickable areas and links

### 2.2. Item

The `item` is an object that can be stored in the inventory and used later in combination with a `target`.

### 2.3. Target

The `target` is an object that can interact with an `item`.

### 2.4. Machine

The `machine` is an interactive object triggering an action.

There are several sub-categories used in the mini-games:
- form (using a syntax similar to the MOODLE Gap Fill)
- 

### 2.5. Lock

The `lock` is an interactive object waiting for a code (numerical or not) to trigger an action. Most of the time, this is the final exit.
There are several sub-categories used in the mini-games:

- textfield
- numerical
- digitlock[n] where `n` is the number of digits.
- keypad

