# 
## Storyboard

All the mini-game is described in a JSON file termed 'storyboard.json'. This file is an array of various objects belonging to these five categories:
- scene
- item
- target
- machine
- lock

Each object is defined by a unique ID.

### The Scene

The `scene` is composed of `children` corresponding to clickable areas and links

### The Item

The `item` is an object that can be stored in the inventory and used later in combination with a `target`.

### The Target

The `target` is an object that can interact with an `item`.

### The machine

The `machine` is an interactive object triggering an action.

There are several sub-categories used in the mini-games:
- form (using a syntax similar to the MOODLE Gap Fill)
- 

### The lock

The `lock` is an interactive object waiting for a code (numerical or not) to trigger an action. Most of the time, this is the final exit.
There are several sub-categories used in the mini-games:

- textfield
- numerical
- digitlock
- keypad

